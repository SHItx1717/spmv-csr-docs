# 《计算机组成与体系结构》课程项目报告

**题目编号与名称：#5（SpMV/CSR 稀疏矩阵向量乘 CPU 优化）**

## 队员信息

| 角色 | 姓名 | 学号 |
|---|---|---|
| 组长 | 石婷萱 | 2024141530095 |
| 组员 1 | （无，单人组队） | —— |
| 组员 2 | （无，单人组队） | —— |

## 仓库信息

| 项目 | 地址 |
|---|---|
| 上游原始仓库（fork 来源） | https://github.com/weifengliu-ssslab/Benchmark_SpMV_using_CSR5 |
| 核心仓库（代码 + commit 历史，即上游 fork） | https://github.com/SHItx1717/spmv-csr （GitHub 上 fork 自上述上游，完整历史见 `master` 分支） |
| 资料仓库（文档 / 资料 / 日志） | https://github.com/SHItx1717/spmv-csr-docs |
| 向上游 PR | 已向同主题开源项目 ddemidov/amgcl 提交 PR #327（https://github.com/ddemidov/amgcl/pull/327 ，修复其 OpenMP 构建开关 issue #235，截至提交时状态 open、待 review；核心仓库 fork 来源为 CSR5，见第六节） |

> 说明：三个仓库均已在 GitHub 创建并推送（public）；核心仓库 `spmv-csr` 已直接 fork 自上游（fork 关系为仓库级元数据，与分支内容无关），本地另以 `upstream` remote 关联原始上游；原个人 fork 地址 `SHItx1717/Benchmark_SpMV_using_CSR5` 已重命名为 `spmv-csr`（旧 URL 自动重定向）。

---

## 一、背景与选题

稀疏矩阵向量乘（Sparse Matrix-Vector Multiplication，SpMV）计算 \(y=Ax\)，其中 \(A\) 为稀疏矩阵，是科学计算、有限元、图分析、推荐系统与迭代线性求解器（CG、GMRES 等）中最核心的内核之一。真实矩阵非零元占比常不足 1%，故采用压缩稀疏行格式（CSR）：`row_ptr`（长度 n+1）、`col_idx` 与 `values`（长度均为 nnz）三个数组。CSR 下 SpMV 算术强度极低（每非零元约 2 次浮点运算、读取约 12 字节，理论算术强度仅约 0.16 FLOP/Byte），属典型**内存带宽/随机访存受限**内核，适合对照存储层次、缓存、并行与 Roofline 模型。

**选题理由**：题目边界清晰、可在普通笔记本 CPU 完整复现，不依赖昂贵 GPU；同时覆盖串行优化（依赖链、展开、ILP）、共享内存并行（OpenMP 调度与负载均衡）、缓存局部性与带宽分析；SuiteSparse 提供公开真实矩阵，来源与许可清晰。

**基础版与进阶版范围**：

- **基础版**：CSR 存储与 Matrix Market（`.mtx`）读取（coordinate real/integer/pattern、symmetric 自动展开、重复列合并、按列排序）；朴素串行基线与 OpenMP 并行版本；真实矩阵正确性校验与计时。
- **进阶版**：串行 4 路累加器/循环展开；OpenMP 静态行块调度替代 `schedule(dynamic,1)` 并在行间复用累加器；线程数扫描（1/2/4/8/16）；GFLOPS/带宽/加速比与 Roofline 分析；可复现脚本与原始 CSV 入库。
- 受单人工作量与无独立 GPU 限制，**未**实现 GPU/CUDA、SIMD gather 内联汇编与矩阵重排序，列为后续工作。

## 二、方法与系统结构

### 基线系统与运行方式

朴素串行 `spmv_serial`：逐行、行内单累加器顺序累加。并行基线 `spmv_omp`：`#pragma omp parallel for num_threads(T) schedule(dynamic,1)` 按行并行。`benchmark.cpp` 负责参数解析、读取、warmup/repeat 计时、均值/最小/最大/标准差、GFLOPS 与理论最小流量带宽、与串行参考的最大相对误差、CSV 追加。

构建（MSYS2 UCRT64 GCC 15.2.0）：

```
g++ -std=c++17 -O3 -march=native -fopenmp -Wall -Wextra -I src src/*.cpp -o build/spmv_bench.exe
```

脚本：`scripts/build.ps1` 编译；`download_matrices.ps1` 下载解压；`run_all_bench.ps1` 基线；`run_opt_bench.ps1` 优化版；`make_figures.py` 汇总绘图。

### 优化思路

1. **串行 ILP（`serial_unroll`）**：4 个独立累加器 s0..s3 每次处理 4 个非零元，打破 `sum +=` 依赖链，提升指令级并行。本实现以循环展开与多累加器为主，**未显式编写 SIMD 向量指令、也未反汇编验证编译器生成向量指令**，不表述为已完成的 SIMD 向量化；显式 SIMD gather 列为后续工作。
2. **OpenMP 静态调度 + 行内累加（`omp_static`）**：FEM/结构矩阵行宽较均匀，改用 `schedule(static)` 把行均分到线程，消除 `dynamic,1` 逐行原子调度开销；行内复用 4 路累加器。
3. **并行划分**：按行划分，`y[r]` 仅由第 r 行计算，线程间无写冲突、无需归约；共享只读 `x/col_idx/values`。

### 数据流

`.mtx` → `read_mtx`（解析/对称展开/合并/排序）→ CSR 三数组 → SpMV 内核（serial/omp/serial_unroll/omp_static）→ 输出 y；计时统计写入 `results/*.csv` → `make_figures.py` 生成 `summary.csv` 与 4 张图。

## 三、实验设置

### 软硬件环境

- CPU：12th Gen Intel Core i5-1240P，12 核 16 线程（4P+8E 混合架构），支持 AVX2；
- 内存：16 GB DDR4，无独立加速卡；
- OS：Windows 11 家庭中文版 10.0.26100（64 位）；
- 编译器：MSYS2 UCRT64 GCC 15.2.0（x86_64-w64-mingw32），OpenMP 可用（max threads=16）；
- flags：`-std=c++17 -O3 -march=native -fopenmp -Wall -Wextra`；
- 脚本/绘图：PowerShell 7.6.4；Python 3.13 + matplotlib 3.11 / pandas 3.1（项目内 `.venv`）。

### 输入数据与来源

全部来自 SuiteSparse Matrix Collection（https://sparse.tamu.edu/），Matrix Market 格式，访问日期 2026-12-17。据官网 About 页，**矩阵数据本身为 CC-BY 4.0 许可**，使用需署名（Kolodziej et al., JOSS 2019；Davis & Hu, ACM TOMS 2011）；本项目仅本地实验、未重新分发原始矩阵（`data/` 被 .gitignore 忽略）。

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

- **指标**：单次耗时取 repeat 均值（另记 min/max/std）；GFLOPS = 2·nnz/t；带宽按理论最小流量估算 BW = (nnz·12 + (rows+1)·4 + rows·8)/t（不含随机访存额外 DRAM 流量，为保守估计）。
- **次数/预热**：warmup=10、repeat=30，计时仅包裹正式调用，不含读取与校验；表格用 30 次均值。
- **正确性**：非串行实现与串行参考逐元素比较最大相对误差；正式结果均 ≤ 7.2e-7。
- **线程扫描**：1/2/4/8/16；串行固定单线程。
- **复现**：原始 CSV 提交 Git；`make_figures.py` 合并去重（同矩阵×实现×线程取最快一次）生成 summary.csv 与图。

## 四、结果与分析

### 数据表（平均耗时 ms，warmup10/repeat30）

| 矩阵 | 朴素串行 | 串行+4路累加 | OMP静态 t=1 | t=2 | t=4 | t=8 | t=16 |
|---|---:|---:|---:|---:|---:|---:|---:|
| bcsstk18 | 0.2354 | 0.1196 | 0.1239 | 0.1069 | 0.1134 | 0.1561 | 0.1834 |
| bcsstk30 | 2.1594 | 1.6097 | 1.4403 | 0.9774 | 0.9780 | 0.7429 | 0.6241 |
| bcsstk31 | 1.1337 | 1.0508 | 1.2244 | 0.7433 | 0.3288 | 0.3470 | 0.3935 |
| bcsstk32 | 2.0072 | 1.3874 | 1.3830 | 1.3398 | 0.9886 | 0.9426 | 0.6563 |
| cfd1 | 2.1573 | 1.3954 | 1.1507 | 0.9040 | 0.6788 | 0.6677 | 0.5421 |
| af_shell1 | 18.3404 | 14.8203 | 14.4593 | 10.9624 | 7.2979 | 5.6194 | 5.2025 |

### 最佳配置加速比

| 矩阵 | 最佳配置 | 最佳耗时(ms) | GFLOPS | 带宽(GB/s) | 加速比 |
|---|---|---:|---:|---:|---:|
| bcsstk18 | OMP静态 t=2 | 0.1069 | 2.79 | 18.08 | **2.20×** |
| bcsstk30 | OMP静态 t=16 | 0.6241 | 6.55 | 39.85 | **3.46×** |
| bcsstk31 | OMP静态 t=4 | 0.3288 | 7.19 | 44.42 | **3.45×** |
| bcsstk32 | OMP静态 t=16 | 0.6563 | 6.14 | 37.66 | **3.06×** |
| cfd1 | OMP静态 t=16 | 0.5421 | 6.75 | 42.04 | **3.98×** |
| af_shell1 | OMP静态 t=16 | 5.2025 | 6.76 | 41.73 | **3.53×** |

### 图

- 图1 各矩阵最佳加速比：`results/figures/fig_speedup.png`
- 图2 omp_static 线程扩展性：`results/figures/fig_thread_scaling.png`
- 图3 GFLOPS 与带宽对比：`results/figures/fig_gflops_bw.png`
- 图4 Roofline 散点：`results/figures/fig_roofline.png`

### 分析

1. **串行 ILP 稳定有效但受带宽限制**：4 路累加器使串行在 6 矩阵上加速 1.97/1.34/1.08/1.45/1.55/1.24×；小矩阵 bcsstk18 收益最大（工作集可入缓存），大矩阵 af_shell1 受带宽约束收益有限（1.24×）。
2. **朴素 OpenMP dynamic,1 反而变慢，静态调度是关键**：omp 单线程即比串行慢 1.5–7.3 倍（af_shell1 66.1 vs 18.34ms），因逐行原子调度开销；t=2 在混合架构上还出现竞争/调度混乱。改 omp_static 后 t=1 恢复到与串行累加相当。
3. **并行加速与规模、行宽均匀度相关**：大矩阵 16 线程取得 3.06–3.98×；bcsstk31 在 t=4 即最佳（3.45×，44.4 GB/s），继续加线程略降（带宽饱和 + 混合架构开销）；最小 bcsstk18 最佳仅 2.20× 且在 t=2，高线程因 fork/join 与调度开销变慢。
4. **Roofline/带宽对照**：理论 AI 仅 0.154–0.164 FLOP/Byte，处带宽受限区；串行最小流量估算带宽仅 8–13 GB/s，优化后高点 37.7–44.4 GB/s。需注意：该带宽为“理论最小字节流量/时间”估算，**非 STREAM/硬件计数器测得的 DRAM 峰值**；bcsstk31 等估算值（44.4 GB/s）略高于约 42 GB/s 经验参考量级，因最小流量口径未计随机 gather 额外流量、部分工作集可能命中缓存且亚毫秒计时有波动，故参考线不是严格硬件上限；af_shell1 t=8 后趋缓，8 线程左右并发访存已较充分。
5. **CPI/缓存对照**：串行对 col_idx 顺序读、对 x 随机 gather，x 局部性取决于非零模式；工作集超末级缓存后随机访存延迟主导 CPI，ILP 难以掩盖；多线程通过并发内存请求提高 MLP、隐藏延迟，是大矩阵并行加速主因；小矩阵工作集驻留缓存，并行收益被开销抵消。

## 五、结论

**结论**：在无 GPU 的 i5-1240P 上完整实现 SpMV/CSR 读取、串行基线、OpenMP 基线与两版优化（串行 4 路累加、OpenMP 静态调度 + 行内累加），6 个真实矩阵正确性误差 ≤7.2e-7，最佳相对朴素串行加速 **2.20–3.98×**，大矩阵达 6.1–7.2 GFLOPS、37.7–44.4 GB/s（最小流量估算口径，非硬件峰值）。SpMV 为带宽受限内核：串行 ILP 收益有限，静态调度与多线程并发访存是主要加速来源，线程数需结合规模与带宽饱和点选择。

**不足**：未用硬件计数器测真实 DRAM 流量/缓存命中率/CPI；未实现 SIMD gather 与矩阵重排序；未在程序内固化线程亲和绑定；仅覆盖对称 FEM 矩阵，缺非对称图矩阵；未做 float 量化压缩。

**下一步**：perf/PCM/VTune 测量；AVX2 gather 与 Cuthill–McKee 重排；guided 调度与亲和绑定；补充非对称图矩阵与 float 版本；更大规模矩阵与多核服务器复测。

**进阶版完成情况**：已完成并行（OpenMP 静态 + 线程扫描）、串行循环展开与指令级并行（4 路累加器）、按行静态数据划分、Roofline/带宽估算分析与可复现脚本/原始数据；未完成显式 SIMD 向量化（gather 内联）、GPU 与矩阵重排序，原因是单人工作量与无独立 GPU，优先保证 CPU 方案正确性、可复现性与报告完整性。

## 六、AI 使用说明

- **代码**：AI 辅助生成/重构 CSR 结构、MTX 读取器、SpMV 内核、基准程序与脚本初稿；本人逐行审阅修正参数名、中文路径编码（MinGW filesystem 对中文绝对路径报错，改相对路径）、调度策略与 CSV 口径，并编译运行通过。
- **资料**：AI 协助检索下载 URL、组名与许可；维度/nnz/类型/年份与 CC-BY 4.0 许可均以 sparse.tamu.edu 官网为准。
- **文档**：AI 辅助起草报告与资料仓库文档骨架；性能数字均来自 results/ 提交的原始 CSV，由脚本汇总。
- **调试**：AI 协助定位 dynamic,1 调度开销、混合架构线程倒退、中文路径与 venv 问题；修复均经复跑验证。
- **开源贡献（PR）**：主线完成后，在 AI 辅助下对同主题活跃开源稀疏求解库 `ddemidov/amgcl`（C++/OpenMP，MIT）做了低风险构建改进：针对 issue #235「OpenMP 被找到即无条件启用、无法关闭」，在顶层 `CMakeLists.txt` 增加 `AMGCL_USE_OPENMP` 选项（默认 ON 保持兼容），仅在启用时 `find_package(OpenMP)` 并传递标志。改动仅 1 个文件（+14/−8 行），未改 C++ 源码；本机用 UCRT64 GCC 15.2.0 + CMake 4.2.3 + Ninja 做 ON/OFF 双配置验证（ON 时编译规则含 `-fopenmp`，OFF 时为 0 处且消费者程序仍编译链接成功），随后提交 PR #327（https://github.com/ddemidov/amgcl/pull/327 ）。该 PR 面向与本项目同域的第三方开源项目，**并非**核心仓库 fork 来源（CSR5）；是否计入课程「PR 被上游合并」加分以教师评阅口径为准，截至本报告提交时 PR 尚待维护者 review、未合并。
- **验证方式**：非串行实现与串行参考比对误差（≤7.2e-7）；统一 warmup10/repeat30 重复测量、原始 CSV 入库；图表由 make_figures.py 自动生成、与 summary.csv 一致；代码与 commit 历史保留在核心仓库供复核；外部 PR 的改动、验证命令与链接保留在资料仓库实验日志中。
