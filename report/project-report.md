# 《计算机组成与体系结构》课程项目报告

**题目编号与名称：#5（SpMV/CSR 稀疏矩阵向量乘 CPU 优化）**

## 队员信息

| 角色 | 姓名 | 学号 |
|---|---|---|
| 组长 | 石婷萱 | 2024141530095 |
| 组员 1 | 无（单人组队） | — |
| 组员 2 | 无（单人组队） | — |

## 仓库信息

| 仓库 | URL |
|---|---|
| 上游原始仓库（fork 来源） | https://github.com/weifengliu-ssslab/Benchmark_SpMV_using_CSR5 |
| 核心仓库（代码 + commit 历史） | https://github.com/SHItx1717/spmv-csr （GitHub 上 fork 自上述上游，完整历史见 `master` 分支） |
| 资料仓库（文档 / 资料 / 日志） | https://github.com/SHItx1717/spmv-csr-docs |
| 向上游 PR | 核心仓库 fork 上游 CSR5：https://github.com/weifengliu-ssslab/Benchmark_SpMV_using_CSR5/pull/14 （2026-12-31 提交，open 待审核）；同域第三方：https://github.com/ddemidov/amgcl/pull/327 （2026-12-17 已合并，详见第六节） |


> 说明：三个仓库均已在 GitHub 创建并推送（public）；核心仓库 `spmv-csr` 已直接 fork 自上游（fork 关系为仓库级元数据，与分支内容无关），本地另以 `upstream` remote 关联原始上游；原个人 fork 地址 `SHItx1717/Benchmark_SpMV_using_CSR5` 已重命名为 `spmv-csr`（旧 URL 自动重定向）。

---

## 一、背景与选题

稀疏矩阵向量乘（Sparse Matrix-Vector Multiplication，SpMV）计算 \(y=Ax\)，其中 \(A\) 为稀疏矩阵，是科学计算、有限元、图分析、推荐系统与迭代线性求解器（CG、GMRES 等）中最核心的内核之一。真实矩阵非零元占比常不足 1%，故采用压缩稀疏行格式（CSR）：`row_ptr`（长度 n+1）、`col_idx` 与 `values`（长度均为 nnz）三个数组。CSR 下 SpMV 算术强度极低（每非零元约 2 次浮点运算、读取约 12 字节，理论算术强度仅约 0.16 FLOP/Byte），属典型**内存带宽/随机访存受限**内核，适合对照存储层次、缓存、并行与 Roofline 模型。

**选题理由**：题目边界清晰、可在普通笔记本 CPU 完整复现，不依赖昂贵 GPU；同时覆盖串行优化（依赖链、展开、ILP）、共享内存并行（OpenMP 调度与负载均衡）、缓存局部性与带宽分析；SuiteSparse 提供公开真实矩阵，来源与许可清晰。

**基础版与进阶版范围**：

1. **基础版**：CSR 存储与 Matrix Market（`.mtx`）读取（coordinate real/integer/pattern、symmetric 自动展开、重复列合并、按列排序）；朴素串行基线与 OpenMP 并行版本；真实矩阵正确性校验与计时。
2. **进阶版**：串行 4 路累加器/循环展开；OpenMP 静态行块调度替代 `schedule(dynamic,1)` 并在行间复用累加器；线程数扫描（1/2/4/8/16）；GFLOPS/带宽/加速比与 Roofline 分析；可复现脚本、跨平台 Makefile 与原始 CSV 入库；并额外完成自动化正确性单元测试、STREAM 风格实测带宽微基准、static/dynamic/guided 调度策略隔离对比，以及 P2 扩展（`omp_guided` 与 float32 量化 `omp_static_f32` 的同会话对比 + float32 双口径精度分析，见第三、四节）。
受单人工作量与无独立 GPU 限制，**未**实现 GPU/CUDA、SIMD gather 内联汇编与矩阵重排序，列为后续工作。

## 二、方法与系统结构

### 基线系统与运行方式

朴素串行 `spmv_serial`：逐行、行内单累加器顺序累加。并行基线 `spmv_omp`：`#pragma omp parallel for num_threads(T) schedule(dynamic,1)` 按行并行。`benchmark.cpp` 负责参数解析、读取、warmup/repeat 计时、均值/最小/最大/标准差、GFLOPS 与理论最小流量带宽、与串行参考的最大相对误差、CSV 追加。

构建（MSYS2 UCRT64 GCC 15.2.0）：

```
g++ -std=c++17 -O3 -march=native -fopenmp -Wall -Wextra -I src src/*.cpp -o build/spmv_bench.exe
```

脚本：`build.ps1` 编译主基准；`download_matrices.ps1` 下载解压；`run_all_bench.ps1` 基线；`run_opt_bench.ps1` 优化版；`run_tests.ps1` 单元测试；`run_bandwidth.ps1` 带宽微基准；`run_schedule_bench.ps1` 调度对比；`run_p2_bench.ps1` P2 对比；`run_f32_accuracy.ps1` float32 精度分析；`make_figures.py` 汇总绘图（7 张图）。仓库另提供跨平台 `Makefile`（Linux / macOS / MSYS2-UCRT64：`make`、`make test`、`make check` 串起构建/测试/随机冒烟/结果校验、`make figures`）与 MIT `LICENSE`；下载矩阵后可用 `scripts/verify_data.ps1` 对照 `data/checksums.sha256` 校验 6 个归档与解压后 `.mtx` 的 SHA256；PowerShell 脚本按 `CXX` → 本机 MSYS2 UCRT64 → `PATH` 中 `g++` 顺序探测编译器（避免命中 `PATH` 中旧 MinGW），`build.ps1` 改用相对输出路径。单元测试、带宽、调度与精度分析程序各自含 `main`，不被 `build.ps1`（仅编译 `src/*.cpp` 到同一 exe）纳入，由对应脚本在 ASCII 临时目录单独编译，以兼容非 ASCII 仓库路径下 MinGW `ld` 的输出路径编码问题。

### 优化思路

1. **串行 ILP（`serial_unroll`）**：4 个独立累加器 s0..s3 每次处理 4 个非零元，打破 `sum +=` 依赖链，提升指令级并行。本实现以循环展开与多累加器为主，**未显式编写 SIMD 向量指令、也未反汇编验证编译器生成向量指令**，不表述为已完成的 SIMD 向量化；显式 SIMD gather 列为后续工作。
2. **OpenMP 静态调度 + 行内累加（`omp_static`）**：FEM/结构矩阵行宽较均匀，改用 `schedule(static)` 把行均分到线程，消除 `dynamic,1` 逐行原子调度开销；行内复用 4 路累加器。
3. **guided 调度（`omp_guided`）**：与 `omp_static` 完全相同的行内 4 路累加器，仅把调度改为 `schedule(guided)`，在正式优化内核上复核 4.3 节朴素内核下“guided 在大矩阵高线程更优”的结论是否成立（见 4.4）。
4. **float32 量化（`omp_static_f32`）**：`values/x/y` 由 double 压缩为 float（`col_idx/row_ptr` 仍 int32），每非零元最小流量由 12 B 降至 8 B（$-33\%$），静态调度 + 行内 4 路 float 累加；访存模式与并行划分不变，以精度换带宽。另写 `tools/f32_accuracy.cpp` 在全 1 / 固定种子随机右端向量下评估逐元素与相对 $L_2$ 误差（见 4.4）。
5. **调度策略隔离对比（补充实验）**：`tools/schedule_bench.cpp` 使用**同一朴素行并行内核**（行内单累加器，不含 4 路累加器），仅把调度改为 static / dynamic,1 / guided，在 6 矩阵 × 1/2/4/8/16 线程下统一测量（见 4.3）。该实验隔离“调度策略”变量，其绝对耗时与正式优化版 `omp_static`（static + 行内 4 路累加）**不可直接比较**。
6. **并行划分**：按行划分，`y[r]` 仅由第 r 行计算，线程间无写冲突、无需归约；共享只读 `x/col_idx/values`。

### 数据流

`.mtx` → `read_mtx`（解析/对称展开/合并/排序）→ CSR 三数组 → SpMV 内核（serial/omp/serial_unroll/omp_static/omp_guided/omp_static_f32）→ 输出 y；计时统计写入 `results/bench_*.csv` → `make_figures.py` 生成 `summary.csv`、`p2_summary.csv` 与 7 张图。独立工具 `tests/test_csr.cpp`（77 项断言）、`tools/bandwidth_bench.cpp`（STREAM 带宽）、`tools/schedule_bench.cpp`（调度对比）、`tools/f32_accuracy.cpp`（float32 精度）作为质量与测量工具并行存在。

## 三、实验设置

### 软硬件环境

1. CPU：12th Gen Intel Core i5-1240P，12 核 16 线程（4P+8E 混合架构），支持 AVX2；
2. 内存：16 GB DDR4，无独立加速卡；
3. OS：Windows 11 家庭中文版 10.0.26100（64 位）；
4. 编译器：MSYS2 UCRT64 GCC 15.2.0（x86_64-w64-mingw32），OpenMP 可用（max threads=16）；
5. flags：`-std=c++17 -O3 -march=native -fopenmp -Wall -Wextra`；
6. 脚本/绘图：PowerShell 7.6.4；Python 3.13 + matplotlib 3.11 / pandas 3.1（项目内 `.venv`）。

### 输入数据与来源

全部来自 SuiteSparse Matrix Collection（https://sparse.tamu.edu/），Matrix Market 格式，2026-12-17 访问下载。该数据集无单独语义版本号，本文以 **2026-12-17 访问下载的官网矩阵文件快照**为版本标识（各矩阵详情页与 `.mtx` 文件头保留组名、年份与原始出处）。据官网 About 页，**矩阵数据本身为 CC-BY 4.0 许可**，使用需署名（Kolodziej et al., JOSS 2019；Davis & Hu, ACM TOMS 2011）；本项目仅本地实验、未重新分发原始矩阵（`data/` 被 .gitignore 忽略）。

| 矩阵 | 组 | 行数=列数 | nnz（程序读入） | 类型/领域 | 年份 |
|---|---|---:|---:|---|---:|
| bcsstk18 | HB | 11,948 | 149,090 | 结构工程刚度矩阵 | 1986 |
| bcsstk30 | HB | 28,924 | 2,043,492 | 结构工程（海上平台） | 1986 |
| bcsstk31 | HB | 35,588 | 1,181,416 | 结构工程 | 1986 |
| bcsstk32 | HB | 44,609 | 2,014,701 | 结构工程 | 1986 |
| cfd1 | Rothberg | 70,656 | 1,828,364 | 计算流体力学压力矩阵 | 1997 |
| af_shell1 | Schenk_AFE | 504,855 | 17,588,875 | 钣金成形有限元壳（不定） | 2003 |

> nnz 为 symmetric 展开后的总数；官网 Nonzeros/Pattern Entries 多为上三角/模式计数，展开后更大，属预期。随机矩阵仅用于冒烟与正确性校验。

### 测法与口径

1. **主基准指标**：单次耗时取 repeat 均值（另记 min/max/std）；GFLOPS = 2·nnz/t；带宽按理论最小流量估算 BW = (nnz·12 + (rows+1)·4 + rows·8)/t（不含随机访存额外 DRAM 流量，为保守估计）。
2. **主基准次数/预热**：warmup=10、repeat=30，计时仅包裹正式调用，不含读取与校验；表格用 30 次均值。
3. **正确性（正式基准）**：非串行实现与串行参考逐元素比较最大相对误差；正式结果均 ≤ 7.2e-7。
4. **自动化单元测试**：`tests/test_csr.cpp` 不依赖第三方框架，共 77 项断言，覆盖 MTX 解析（general / symmetric 展开 / 重复列合并 / pattern 默认值）、手算小矩阵 SpMV、serial/omp/omp_static/serial_unroll/omp_guided 与串行参考一致性、`max_rel_diff` 语义、float32 内核相对 double 参考误差（$<10^{-4}$）、MTX 错误路径（缺文件/缺头/非法维度/坏条目/越界/坏值/截断输入）、空矩阵/对称 pattern/矩形矩阵/空行/乱序重复项/线程数大于行数边界，以及 `make_random` 在 `nnz_per_row > cols` 时的截断与非法参数边界；`scripts/run_tests.ps1`（或 `make test`）一键运行，输出存档 `results/test_output.txt`（本机 77 checks / 0 failures）。
5. **STREAM 风格带宽微基准**：`tools/bandwidth_bench.cpp`，n=2^25 元素/数组（256 MB/数组，3 个数组约 768 MB，远超末级缓存），copy/scale/add/triad 四内核；按 STREAM 惯例计流量（copy/scale 16 B/元素，add/triad 24 B/元素），warmup=5、repeat=20，报告 mean/min 对应 mean/peak GB/s 与校验和；线程扫描 1/2/4/8/16。
6. **调度策略对比**：`tools/schedule_bench.cpp` 同一朴素内核仅切换 static/dynamic,1/guided，warmup=10、repeat=30，6 矩阵 × 1/2/4/8/16 线程；隔离调度变量，绝对耗时不与含 4 路累加器的正式 `omp_static` 直接比较。
7. **P2 同会话 A/B/C 对比**：`scripts/run_p2_bench.ps1` 对 6 矩阵 × 1/2/4/8/16 线程 ×（serial、omp_static、omp_guided、omp_static_f32）统一测量，warmup=10、repeat=30；采集两轮 `results/bench_p2_*.csv`，`make_figures.py` 合并后同矩阵×实现×线程取 `mean_ms` 最小的一次。本机混合 P/E 核与瞬时负载使亚毫秒计时有会话间波动，故 P2 仅作同会话相对比较，绝对耗时与 4.1 表不可跨会话直接比较。float32 最小流量带宽口径为 `(nnz·8+(rows+1)·4+rows·4)/t`。
8. **float32 精度分析**：`tools/f32_accuracy.cpp` 在“全 1 右端向量”（与主基准一致，对刚度矩阵相当于近似刚体模态）与“固定种子 12345、uniform[-1,1] 随机右端向量”（`x` 也先转 float，端到端量化）下比较 `spmv_omp_static_f32` 与 double 串行参考，报告最大绝对误差、最大逐元素相对误差、相对 L2 误差 `||y-y_ref||_2/||y_ref||_2` 与平均绝对误差，结果存 `results/f32_accuracy.csv`。
9. **线程扫描**：1/2/4/8/16；串行固定单线程。
10. **复现**：原始 CSV（`bench_all_*`、`bench_opt_*`、`bench_schedule_*`、`bench_p2_*`、`bandwidth_*`、`f32_accuracy.csv`）与 `test_output.txt` 提交 Git；`make_figures.py` 合并去重（同矩阵×实现×线程取最快一次）生成 summary.csv、p2_summary.csv 与 7 张图；`scripts/validate_results.py` 校验汇总 CSV 字段、数值公式与图表完整性，`scripts/verify_data.ps1` 按 `data/checksums.sha256` 校验矩阵 SHA256 后再运行基准。

## 四、结果与分析

### 4.1 主基准数据表（平均耗时 ms，warmup10/repeat30）

| 矩阵 | 朴素串行 | 串行+4路累加 | OMP静态 t=1 | t=2 | t=4 | t=8 | t=16 |
|---|---:|---:|---:|---:|---:|---:|---:|
| bcsstk18 | 0.2354 | 0.1196 | 0.1239 | 0.1069 | 0.1134 | 0.1561 | 0.1834 |
| bcsstk30 | 2.1594 | 1.6097 | 1.4403 | 0.9774 | 0.9780 | 0.7429 | 0.6241 |
| bcsstk31 | 1.1337 | 1.0508 | 1.2244 | 0.7433 | 0.3288 | 0.3470 | 0.3935 |
| bcsstk32 | 2.0072 | 1.3874 | 1.3830 | 1.3398 | 0.9886 | 0.9426 | 0.6563 |
| cfd1 | 2.1573 | 1.3954 | 1.1507 | 0.9040 | 0.6788 | 0.6677 | 0.5421 |
| af_shell1 | 18.3404 | 14.8203 | 14.4593 | 10.9624 | 7.2979 | 5.6194 | 5.2025 |

**最佳配置加速比**

| 矩阵 | 最佳配置 | 最佳耗时(ms) | GFLOPS | 带宽(GB/s) | 加速比 |
|---|---|---:|---:|---:|---:|
| bcsstk18 | OMP静态 t=2 | 0.1069 | 2.79 | 18.08 | **2.20×** |
| bcsstk30 | OMP静态 t=16 | 0.6241 | 6.55 | 39.85 | **3.46×** |
| bcsstk31 | OMP静态 t=4 | 0.3288 | 7.19 | 44.42 | **3.45×** |
| bcsstk32 | OMP静态 t=16 | 0.6563 | 6.14 | 37.66 | **3.06×** |
| cfd1 | OMP静态 t=16 | 0.5421 | 6.75 | 42.04 | **3.98×** |
| af_shell1 | OMP静态 t=16 | 5.2025 | 6.76 | 41.73 | **3.53×** |

图2 各矩阵最佳加速比：`results/figures/fig_speedup.png`；图3 线程扩展性：`fig_thread_scaling.png`；图4 GFLOPS/带宽：`fig_gflops_bw.png`；图5 STREAM 带宽见 4.2；图6 调度对比见 4.3；图7 P2 对比见 4.4；图8 Roofline：`fig_roofline.png`。

### 4.2 STREAM 风格实测带宽

triad 内核 mean/peak 带宽（n=2^25，warmup5/repeat20）：

| 线程数 | mean 带宽 (GB/s) | peak 带宽 (GB/s) |
|---:|---:|---:|
| 1 | 20.16 | 22.21 |
| 2 | 27.32 | 28.47 |
| 4 | 34.47 | 42.45 |
| 8 | 40.50 | 44.90 |
| 16 | 48.71 | 49.89 |

t=16 时 copy/scale/add/triad 的 peak 分别为 46.85/46.19/49.62/49.89 GB/s。图5：`results/figures/fig_bandwidth.png`。

单线程 triad 峰值仅约 22 GB/s，说明单核无法打满内存带宽；多线程下带宽持续上升，t=8 后边际递减，t=16 连续流式峰值约 **49.9 GB/s**（mean 约 48.7）。该值为**连续流式访问**的独立实测；SpMV 因随机 gather 与间接寻址，其最小流量估算带宽（37.7–44.4 GB/s）低于该流式峰值，符合预期。

### 4.3 OpenMP 调度策略对比

t=16 时三种调度在同一朴素内核下的平均耗时（ms，warmup10/repeat30）：

| 矩阵 | static | dynamic,1 | guided | guided 相对 static |
|---|---:|---:|---:|---:|
| bcsstk18 | 0.1086 | 0.6721 | 0.1715 | 0.63×（小矩阵噪声） |
| bcsstk30 | 0.9434 | 1.9950 | 0.4693 | **2.01×** |
| bcsstk31 | 0.4026 | 1.7448 | 0.2886 | **1.40×** |
| bcsstk32 | 0.6338 | 2.4415 | 0.4834 | **1.31×** |
| cfd1 | 0.6952 | 3.1977 | 0.4707 | **1.48×** |
| af_shell1 | 4.9269 | 23.0948 | 4.6236 | 1.07× |

图6：`results/figures/fig_schedule.png`（6 矩阵 × 1–16 线程，log 纵轴）。

结果：（1）`dynamic,1` 在所有矩阵与线程数下均显著最慢（t=16 仍 0.67–23.09 ms），因逐行调度点与原子领取开销，单线程也有调度器开销；（2）`guided` 在大矩阵高线程（t=8/16）普遍最快，兼顾负载均衡与较低调度开销（如 bcsstk30 t=16 约为 static 一半耗时）；（3）`static` 在小矩阵与中等线程（如 bcsstk18 t=4 仅 0.079 ms）仍有优势且最简单可复现；（4）小矩阵高线程受 fork/join 与抖动影响大，`guided` 并非处处最优。需强调：本实验内核不含 4 路累加器，绝对耗时与正式 `omp_static` 不可直接比较；表中带宽估算值（如 guided 在 bcsstk30 t=16 的 52.99 GB/s）由最小流量口径与 min 时间计算，可能受缓存命中与计时波动影响而高于 STREAM 流式峰值，**不能**当作实测硬件带宽。

### 4.4 P2 扩展：guided 调度与 float32 量化

新增 `omp_guided`（与 `omp_static` 相同的行内 4 路累加，仅调度改为 `schedule(guided)`）与 `omp_static_f32`（`values/x/y` 为 float，静态调度 + 行内 4 路 float 累加，每非零元最小流量 12 B→8 B）。`run_p2_bench.ps1` 在同一会话内测量 6 矩阵 × 1/2/4/8/16 线程 ×（serial、static、guided、float32），warmup10/repeat30，两轮 `bench_p2_*.csv` 合并取每配置最快均值。

P2 同会话各实现最佳配置平均耗时（ms，括号内为最佳线程数）；最后两列为 float32 相对 static 的加速比，以及 P2 最佳耗时相对 4.1 表正式基线串行的跨会话参考总加速比：

| 矩阵 | static+4路 | guided+4路 | float32+static | f32 / static | f32 / 基线串行 |
|---|---:|---:|---:|---:|---:|
| bcsstk18 | 0.0800 (t=4) | 0.0928 (t=2) | 0.0743 (t=8) | 1.08× | 3.17× |
| bcsstk30 | 0.6383 (t=16) | 0.6857 (t=16) | 0.4285 (t=16) | 1.49× | 5.04× |
| bcsstk31 | 0.3052 (t=16) | 0.3269 (t=16) | 0.2088 (t=8) | 1.46× | 5.43× |
| bcsstk32 | 0.7471 (t=4) | 0.6450 (t=8) | 0.4345 (t=8) | 1.72× | 4.62× |
| cfd1 | 0.6067 (t=16) | 0.6099 (t=4) | 0.4007 (t=16) | 1.51× | 5.38× |
| af_shell1 | 5.1916 (t=8) | 4.8228 (t=16) | 3.6701 (t=16) | 1.42× | 5.00× |

float32 内核相对 double 串行参考的精度（`results/f32_accuracy.csv`）：

| 矩阵 | 全1 逐元素 | 全1 相对 L2 | 随机 逐元素 | 随机 相对 L2 |
|---|---:|---:|---:|---:|
| bcsstk18 | 2.56e2 | 5.72e-8 | 1.01e-4 | 6.91e-8 |
| bcsstk30 | 0 | 0 | 3.26e-6 | 1.03e-7 |
| bcsstk31 | 0 | 0 | 1.83e-6 | 8.22e-8 |
| bcsstk32 | 0 | 0 | 1.07e-6 | 8.62e-8 |
| cfd1 | 3.69e-7 | 2.77e-7 | 3.32e-7 | 7.70e-8 |
| af_shell1 | 1.64e-1 | 1.43e-4 | 2.31e-3 | 8.28e-8 |

图7：`results/figures/fig_p2.png`（16 线程平均耗时与各实现最佳线程加速比，右图相对同会话朴素串行）。

结果：（1）**guided 并非在正式内核上普遍更优**：在含 4 路累加的内核上，guided 仅在 bcsstk32（0.6450 vs 0.7471 ms，1.16×）与 af_shell1（4.8228 vs 5.1916 ms，1.08×）最佳；其余 4 矩阵 static 更快或持平（bcsstk18 guided 慢 16%，bcsstk30/31 慢约 7%）。与 4.3 朴素内核下 guided 在大矩阵高线程普遍占优不同：行内 4 路累加缩短单行执行时间、提高每线程 MLP 后，静态均分已足够均衡，guided 的分块领取与波动反而抵消收益；主方案仍以 static + 4 路累加为默认。（2）**float32 量化额外带来 1.08–1.72× 加速**（多数矩阵 1.42–1.51×），与最小流量 12 B→8 B（−33%）的带宽模型方向一致；t=16 时 f32 最小流量估算带宽 37.1–39.4 GB/s（bcsstk31 最佳线程下达 46.6 GB/s），仍低于 STREAM 峰值 49.9 GB/s。若将 P2 中 float32 最佳耗时与 4.1 表正式基线朴素串行耗时相比（跨会话参考口径），6 矩阵端到端总加速比达 **3.17–5.43×**（均值约 4.77×），明显高于双精度主结果的 2.20–3.98×；该口径仅展示“量化换带宽”的收益上界，主结果仍以双精度为准，且须受下述精度边界约束。（3）**float32 精度边界**：全 1 右端向量下，bcsstk30/31/32 为 pattern 矩阵（元素恒 1）误差为 0，cfd1 为 3.7e-7；bcsstk18/af_shell1 为刚度/不定矩阵，全 1 向量近似零空间方向、行和近零导致严重相消，逐元素最大相对误差被放大至 256 与 0.164（但相对 L2 误差仅 5.7e-8 与 1.4e-4）。改用固定种子随机右端向量后，6 矩阵相对 L2 误差均为 7.7e-8–1.0e-7（单精度机器精度量级），逐元素最大相对误差 3.3e-7–2.3e-3（由个别近零输出行主导）。误差源于量化与病态相消而非内核错误；float32 适合作为带宽受限场景的量化实验，高精度迭代求解仍需 double 累加/迭代精化等混精度方案。

### 4.5 正确性自动化测试

除正式基准“非串行 vs 串行参考”最大相对误差（≤7.2e-7）外，`tests/test_csr.cpp` 提供不依赖外部矩阵的单元测试：手写小矩阵验证 MTX 解析与 symmetric 展开/重复合并/pattern 默认值，手算 3×3 SpMV（y=[5,6,8]），并在 600×600 随机矩阵上校验 serial、omp（t=4 与 t=1）、omp_static、serial_unroll 与串行参考一致；P2 扩展后新增 guided/float32 内核一致性、MTX 错误路径（缺文件/缺头/非法维度/坏条目/越界/坏值/截断输入）、空矩阵/对称 pattern/矩形矩阵/空行/乱序重复项/线程数大于行数边界以及 `make_random` 边界（`nnz_per_row > cols` 截断与非法参数）断言；测试还暴露并修复了复用一个 `CSRMatrix` 对象成功读取时 `col_idx/values` 未清空的缺陷。本机 `run_tests.ps1` 结果为 **77 checks / 0 failures**，输出存档 `results/test_output.txt`，干净 clone 后可一键回归。

### 4.6 结果分析

1. **串行 ILP 稳定有效但受带宽限制**：4 路累加器使串行在 6 矩阵上加速 1.97/1.34/1.08/1.45/1.55/1.24×；小矩阵 bcsstk18 收益最大（工作集可入缓存），大矩阵 af_shell1 受带宽约束收益有限（1.24×）。
2. **朴素 OpenMP dynamic,1 反而变慢，静态调度是关键**：omp 单线程即比串行慢 1.5–7.3 倍（af_shell1 66.1 vs 18.34 ms），因逐行原子调度开销；t=2 在混合架构上还出现竞争/调度混乱。改 omp_static 后 t=1 恢复到与串行累加相当。4.3 隔离对比进一步确认同一朴素内核下 dynamic,1 全面最慢，guided 在大矩阵高线程可优于 static。
3. **并行加速与规模、行宽均匀度相关**：大矩阵 16 线程取得 3.06–3.98×；bcsstk31 在 t=4 即最佳（3.45×，44.4 GB/s），继续加线程略降（带宽饱和 + 混合架构开销）；最小 bcsstk18 最佳仅 2.20× 且在 t=2，高线程因 fork/join 与调度开销变慢。
4. **Roofline/带宽对照（实测校准）**：理论 AI 仅 0.154–0.164 FLOP/Byte，处带宽受限区；串行最小流量估算带宽仅 8–13 GB/s，优化后高点 37.7–44.4 GB/s。STREAM 微基准独立测得连续流式峰值约 **49.9 GB/s**（t=16 triad，mean 约 48.7；单线程约 22），Roofline 参考线据此绘制（图8）。需严格说明：SpMV 的 37.7–44.4 GB/s 为“理论最小字节流量/时间”估算，**非**硬件计数器真实 DRAM 流量，也不同于 STREAM 连续流式口径；随机 gather 使真实访存流量高于最小流量，部分工作集可能命中缓存且亚毫秒计时有波动，估算值不能当严格硬件上限；优化后 SpMV 估算高点（最高 44.4）低于 STREAM 流式峰值（49.9），方向一致、量级合理，原先“估算高于经验参考 42”的表面矛盾在改用实测峰值后消除。af_shell1 t=8 后趋缓，8 线程左右并发访存已较充分。
5. **CPI/缓存对照**：串行对 col_idx 顺序读、对 x 随机 gather，x 局部性取决于非零模式；工作集超末级缓存后随机访存延迟主导 CPI，ILP 难以掩盖；多线程通过并发内存请求提高 MLP、隐藏延迟，是大矩阵并行加速主因；小矩阵工作集驻留缓存，并行收益被开销抵消。
6. **P2 扩展对照**：在正式 4 路累加内核上，guided 仅在 bcsstk32/af_shell1 略优（1.08–1.16×），多数矩阵仍以 static 更稳，说明调度最优性依赖内核展开与矩阵规模，不能把朴素内核结论直接外推；float32 量化以 8 B/nnz 的最小流量换来相对 static 额外 1.08–1.72× 加速，验证了 SpMV 的带宽受限本质；按跨会话参考口径，P2 float32 最佳耗时相对 4.1 表正式基线串行的总加速比达 3.17–5.43×（均值约 4.77×），但全 1 右端向量在病态矩阵上的相消会放大逐元素误差（相对 L2 仍为 1e-8–1e-4，随机右端向量下稳定在 1e-7 量级），量化收益需与数值稳定性一并评估。

## 五、结论

**结论**：在无 GPU 的 i5-1240P 上完整实现 SpMV/CSR 读取、串行基线、OpenMP 基线与四个优化内核（串行 4 路累加、OpenMP 静态调度 + 行内累加、guided 调度 + 4 路累加、float32 量化静态调度），6 个真实矩阵双精度误差 ≤7.2e-7、单元测试 77 项断言全部通过，最佳双精度配置相对朴素串行加速 **2.20–3.98×**，大矩阵达 6.1–7.2 GFLOPS、37.7–44.4 GB/s（最小流量估算口径，非硬件峰值）；若允许 float32 量化，P2 最佳配置相对正式基线串行耗时的总加速比可达 **3.17–5.43×**（跨会话参考口径，均值约 4.77×），但受精度边界约束，仅作为带宽受限场景的可选量化模式；STREAM 实测连续流式带宽峰值约 49.9 GB/s。SpMV 为带宽受限内核：串行 ILP 收益有限，静态调度与多线程并发访存是主要加速来源，线程数需结合规模与带宽饱和点选择；调度隔离对比表明朴素内核下 guided 在大矩阵高线程常优于 static、dynamic,1 因逐行调度开销全面最慢，但 4 路累加优化内核上 guided 优势基本消失（仅 2 个矩阵略优 1.08–1.16×）。P2 扩展中 float32 量化在最小流量 12 B/nnz→8 B/nnz 后相对 double static 再获 1.08–1.72× 加速，验证带宽瓶颈判断；但单精度在刚度/不定矩阵近零空间方向上的相消会放大逐元素误差（随机右端向量下相对 L2 约 1e-7），实际使用需配合混精度与迭代精化。

**不足**：未用硬件计数器测 SpMV 真实 DRAM 流量/缓存命中率/CPI（STREAM 仅测连续流式带宽）；未实现 SIMD gather 与矩阵重排序；未在程序内固化线程亲和绑定（P2 会话间有 ±10–20% 波动）；仅覆盖对称 FEM 矩阵，缺非对称图矩阵；float32 仅实现纯单精度版本，尚未实现 float 存储 + double 累加混精度内核与迭代精化，病态矩阵数值稳定性不足。

**下一步**：perf/PCM/VTune 测量 SpMV 缓存未命中与真实带宽；AVX2 gather 与 Cuthill–McKee 重排；在已完成 static/dynamic/guided 对比基础上结合线程亲和绑定；补充非对称图矩阵；在 float 量化基础上实现混精度（float 存储 + double 累加）与迭代精化并评估端到端收益；更大规模矩阵与多核服务器复测。

**进阶版完成情况**：已完成并行（OpenMP 静态/guided + 线程扫描）、串行循环展开与指令级并行（4 路累加器）、按行静态数据划分、float32 量化、Roofline/带宽估算分析、可复现脚本/跨平台 Makefile（含 `make check` 与结果自动校验 `validate_results.py`）/数据 SHA256 校验/原始数据入库，并额外完成自动化单元测试（77 断言）、STREAM 实测带宽、调度策略隔离对比与 float32 精度分析；未完成显式 SIMD 向量化（gather 内联）、GPU 与矩阵重排序，原因是单人工作量与无独立 GPU，优先保证 CPU 方案正确性、可复现性与报告完整性。

## 六、AI 使用说明

1. **代码**：AI 辅助生成/重构 CSR 结构、MTX 读取器、SpMV 内核（含 `omp_guided` 与 float32 内核）、基准程序、单元测试（`tests/test_csr.cpp`）、STREAM 带宽/调度对比/float32 精度微基准（`tools/`）及 PowerShell/Python 脚本、跨平台 `Makefile`、`LICENSE` 初稿；本人逐行审阅修正参数名、中文路径编码（MinGW filesystem 与 ld 对中文绝对路径报错，改相对路径与 ASCII 临时构建目录）、`PATH` 中旧 MinGW 误命中（改为优先 `CXX` 与 MSYS2 UCRT64）、调度策略与 CSV 口径，并编译运行通过。
2. **调试**：AI 协助定位 dynamic,1 调度开销、混合架构线程倒退、中文路径与 venv 问题、float32 在全 1 右端向量下病态矩阵误差放大（定位为近零空间相消，并以随机右端向量与相对 L2 误差交叉验证）；修复均经复跑验证。
3. **开源贡献（PR）**：其一，向核心仓库的 fork 来源上游 `weifengliu-ssslab/Benchmark_SpMV_using_CSR5` 提交 PR #14（https://github.com/weifengliu-ssslab/Benchmark_SpMV_using_CSR5/pull/14）：新增根目录 `example.mtx`、将各版本 README 运行命令改为 `../example.mtx` 并修正 “Knights Landing” 拼写，回应上游 issue #2；本机用 CMake + UCRT64 GCC 15.2.0 + OpenMP 编译并运行 `./spmv ../example.mtx`，输出 `Check... PASS!`，PR 当前 open 待维护者审核。其二，主线完成后，在 AI 辅助下对同主题活跃开源稀疏求解库 `ddemidov/amgcl`（C++/OpenMP，MIT）做了低风险构建改进：针对 issue #235「OpenMP 被找到即无条件启用、无法关闭」，在顶层 `CMakeLists.txt` 增加 `AMGCL_USE_OPENMP` 选项（默认 ON 保持兼容），仅在启用时 `find_package(OpenMP)` 并传递标志。改动仅 1 个文件（+14/−8 行），未改 C++ 源码；本机用 UCRT64 GCC 15.2.0 + CMake 4.2.3 + Ninja 做 ON/OFF 双配置验证（ON 时编译规则含 `-fopenmp`，OFF 时为 0 处且消费者程序仍编译链接成功），随后提交 PR #327（https://github.com/ddemidov/amgcl/pull/327 ），该 PR 已于 2026-12-17（UTC）被维护者 ddemidov 合并（merge commit f741c2c，1 个文件 +14/−8 行），维护者评论“Thanks, that makes sense”。该 PR 面向与本项目同域的第三方开源项目；是否计入课程「PR 被上游合并」加分以教师评阅口径为准，本报告如实说明其合并事实与归属。
4. **验证方式**：非串行实现与串行参考比对误差（双精度 ≤7.2e-7；float32 另以全 1/随机右端向量双口径评估逐元素与相对 L2 误差），另有 77 项单元测试断言全部通过（`make check` 可一键复核构建、测试、随机冒烟与结果校验）；统一 warmup/repeat 重复测量、原始 CSV 与测试输出入库；图表由 make_figures.py 自动生成、与 summary.csv、p2_summary.csv、f32_accuracy.csv 一致；代码与 commit 历史保留在核心仓库供复核；外部 PR 的改动、验证命令与链接保留在资料仓库实验日志中。

## 参考文献

1. Liu W, Vinter B. CSR5: An Efficient Storage Format for Cross-Platform Sparse Matrix-Vector Multiplication. *ICS'15*, 2015: 339–350.
2. Bell N, Garland M. Implementing Sparse Matrix-Vector Multiplication on Throughput-Oriented Processors. *SC'09*, 2009.
3. Williams S, Waterman A, Patterson D. Roofline: An Insightful Visual Performance Model for Multicore Architectures. *Communications of the ACM*, 2009, 52(4): 65–76.
4. OpenMP Architecture Review Board. *OpenMP Application Programming Interface Specification*, Version 5.0/6.0. https://www.openmp.org/specifications/
5. Davis T A, Hu Y. The University of Florida Sparse Matrix Collection. *ACM TOMS*, 2011, 38(1): 1–25.
6. McCalpin J D. Memory Bandwidth and Machine Balance in Current High Performance Computers. *IEEE TCCA Newsletter*, 1995: 19–25.
