# SpMV/CSR 课程项目 · 资料仓库

本仓库是《计算机组成与体系结构》课程项目（**题目五 · SpMV/CSR 子题**，具体编号以学习通为准）的**资料仓库**，
存放文档、资料收集、实验日志、数据来源与许可、报告正文与 PDF。
代码与 commit 历史在核心仓库 `https://github.com/SHItx1717/spmv-csr`。

## 三仓库关系

| 仓库 | 地址 | 说明 |
|---|---|---|
| 上游原始仓库（fork 来源） | `https://github.com/weifengliu-ssslab/Benchmark_SpMV_using_CSR5` | MIT License，CSR5 跨平台 SpMV 学术基准（ICS'15），含 CPU AVX2 版本 |
| 核心仓库（代码 + commit 历史，**即上游 fork**） | `https://github.com/SHItx1717/spmv-csr` | public，GitHub 上 fork=True、parent 为上述上游；含串行/OpenMP/优化实现、单元测试、带宽/调度微基准、基准脚本、原始 CSV，完整历史在 `master`；`origin` 指向本仓库，`upstream` 指向原始上游 |
| 资料仓库（文档/资料/日志） | `https://github.com/SHItx1717/spmv-csr-docs` | public，本仓库 |
| 改造前独立备份（非核心） | `https://github.com/SHItx1717/spmv-csr-self` | 原独立核心仓库改名保留的备份，评分以 `spmv-csr` 为准 |
| 向上游 PR（fork 来源 CSR5） | [weifengliu-ssslab/Benchmark_SpMV_using_CSR5#14](https://github.com/weifengliu-ssslab/Benchmark_SpMV_using_CSR5/pull/14) | 2026-12-31 提交（目前 open，待维护者审核）：从 `upstream/master` 切出 `add-example-matrix`，新增根目录 `example.mtx`、更新各版本 README 运行路径为 `../example.mtx` 并修正 “Knights Landing” 拼写，回应上游 issue #2；本机 CMake + UCRT64 GCC 15.2.0 + OpenMP 编译运行输出 `Check... PASS!` |
| 同域第三方 PR（**非** fork 来源） | [ddemidov/amgcl#327](https://github.com/ddemidov/amgcl/pull/327) | 修复其 OpenMP 构建开关 issue #235；2026-12-17 提交，同日（UTC 18:34）被维护者 ddemidov 合并（merge commit `f741c2c`，1 file +14/−8）。是否计入课程“PR 被上游合并”加分以教师评阅口径为准 |

> 说明：核心仓库 `spmv-csr` 已在 GitHub 上直接 fork 自上游（fork 关系为仓库级元数据，与分支内容无关），
> 因此不再单列个人 fork 仓库；原 `SHItx1717/Benchmark_SpMV_using_CSR5` 已重命名为 `spmv-csr`（旧 URL 自动重定向）。
> 若后续在学习通/课程群发现老师指定的上游仓库，以指定上游为准，本地代码可平滑迁移。

## 目录结构

```
spmv-csr-docs/
├── README.md
├── docs/
│   ├── 环境记录.md            # 软硬件环境、编译器 flags、实测版本
│   ├── 数据来源与许可.md       # SuiteSparse 矩阵清单、出处、版本、许可（CC-BY 4.0）
│   ├── 项目设计与复现方案.md    # 架构、优化点、口径、commit 阶段与评分对应
│   ├── 实验日志.md            # 按时间记录实验过程、关键数据、踩坑与决策
│   ├── 讨论记录.md            # 选题、设计、调度/量化、SIMD 取舍、PR 策略与验收记录
│   └── course-task-brief.jpg  # 课程任务说明原件（学习通长图归档）
├── report/
│   ├── project-report.tex     # LaTeX 版（ctexart，Tectonic/xelatex 编译）
│   ├── project-report.md      # Markdown 版（与 tex 双轨同步）
│   ├── project-report.pdf     # 编译产物（17 页，8 张图：结构图 + 7 张结果图）
│   └── 项目汇报_SpMV_CSR.pptx # 8 页项目汇报 PPT（在线 Slides 导出）
└── logs/                      # 运行日志与原始输出备份
```

## P1 基础分加固（2026-12-17）

在主线（串行/OpenMP 优化、6 矩阵基准、4 图、报告）之外，额外完成四项可复现加固，代码与原始数据均在核心仓库：

1. **自动化单元测试**：`tests/test_csr.cpp`（P1 阶段 30 项断言，P2 后增至 36 项，2026-12-31 复现加固后增至 77 项；`scripts/run_tests.ps1`），当前 77 checks / 0 failures，输出 `results/test_output.txt`。
2. **STREAM 风格实测带宽**：`tools/bandwidth_bench.cpp`（copy/scale/add/triad，n=2^25，`scripts/run_bandwidth.ps1`）；t=16 triad peak 约 49.9 GB/s，单线程约 22.2 GB/s，数据 `results/bandwidth_*.csv`。
3. **OpenMP 调度策略对比**：`tools/schedule_bench.cpp`（同一朴素内核仅切换 static/dynamic,1/guided，`scripts/run_schedule_bench.ps1`）；dynamic,1 全面最慢，guided 在大矩阵高线程常最快，static 在小矩阵/中线程仍优，数据 `results/bench_schedule_*.csv`。
4. **图表与报告同步**：`scripts/make_figures.py` 生成 6 张图（新增带宽图、调度图，Roofline 参考线改用 STREAM 实测峰值）；报告 tex/md 双轨增补测试、带宽、调度、参考文献并重新编译 PDF。

> 口径提醒：调度对比实验使用不含 4 路累加器的独立朴素内核，其绝对耗时与正式 `omp_static` 优化版不可直接比较；
> STREAM 为连续流式带宽，SpMV 的 37.7–44.4 GB/s 为理论最小流量估算，二者口径不同，报告已严格区分。

## P2 扩展（2026-12-23）

在 P1 基础上完成五项扩展（代码、原始数据与图表在核心仓库，报告已同步并重编译为 17 页）：

1. **跨平台构建与许可**：新增 `Makefile`（Linux / macOS / MSYS2-UCRT64 一键构建 `spmv_bench`、`test_csr`、`bandwidth_bench`、`schedule_bench`、`f32_accuracy`，`make test`/`make figures` 目标）与 MIT `LICENSE`；补 `requirements.txt` 固定绘图依赖、`results/README.md` 数据/图表清单与 `.github/workflows/ci.yml`（Ubuntu GCC+OpenMP 构建 + 单元测试）；PowerShell 脚本按 `CXX`→MSYS2 UCRT64→`PATH` 探测编译器（规避 `PATH` 中旧 MinGW），`build.ps1` 改相对输出路径；`make_random` 增加 `nnz_per_row > cols` 截断保护。
2. **guided 调度正式对比**：新增 `omp_guided`（4 路累加 + `schedule(guided)`）；同会话 A/B 两轮 `bench_p2_*.csv` 合并（每配置取最快）显示 guided 仅在 bcsstk32（1.16×）/ af_shell1（1.08×）最佳，其余矩阵 static 更快或持平——朴素内核上的 guided 优势在 4 路累加内核上基本消失。
3. **float32 量化**：新增 `omp_static_f32`（values/x/y 为 float，静态 + 4 路 float 累加，最小流量 12 B→8 B/nnz），相对同版本 static 额外 1.08–1.72× 加速（多数 1.42–1.51×）；新增 `tools/f32_accuracy.cpp` 双口径精度分析（全 1 / 固定种子随机右端向量，逐元素与相对 L2）：全 1 右端在刚度/不定矩阵 bcsstk18/af_shell1 上因近零空间相消放大至 256/0.164（相对 L2 仅 5.7e-8/1.4e-4），随机右端下 6 矩阵相对 L2 均约 1e-7。
4. **图表与测试**：`make_figures.py` 新增 P2 图（`fig_p2.png`）与 `p2_summary.csv`，结果图由 6 张增至 7 张；缩短带宽图/调度图内标题；单元测试由 30 增至 36 项断言（guided/float32 一致性、`make_random` 边界）；2026-12-31 进一步增至 77 项（MTX 错误路径与边界用例）。
5. **报告双轨同步**：报告 tex/md 增补 P2 节（表 5 耗时对比、表 6 float32 精度、图 7 P2 图），更新方法、口径、结论、不足、下一步与 AI 使用说明，Tectonic 重编译 17 页并逐页核对。

## 复现与结果校验加固（2026-12-31）

1. **边界与错误路径测试**：`tests/test_csr.cpp` 新增 `test_read_errors`、`test_edge_cases`、`test_make_random_invalid`，覆盖缺文件/缺头/非法维度/坏条目/列号越界/坏值/截断输入、空矩阵、对称 pattern、矩形矩阵/空行/乱序重复项、线程数大于行数、`make_random` 非法参数；总断言 36→**77 checks / 0 failures**。测试同时暴露并修复 `read_mtx` 两处健壮性问题：截断输入静默成功、复用 `CSRMatrix` 时 `col_idx/values` 未清空。
2. **结果自动校验**：新增纯标准库 `scripts/validate_results.py`，校验 `summary.csv`、`p2_summary.csv`、`f32_accuracy.csv` 字段/矩阵覆盖/数值公式一致性与 7 张图完整性，并支持 `--smoke` 校验冒烟 CSV；`Makefile` 新增 `smoke`、`validate`、`check` 目标，CI 改为运行 `make check`。
3. **数据完整性校验**：新增 `data/checksums.sha256`（6 个 `.tar.gz` + 6 个解压 `.mtx` 共 12 个文件 SHA256）与 `scripts/verify_data.ps1`；`.gitignore` 白名单允许校验清单入库；本机 12/12 通过。
4. **报告/文档同步**：报告表 5 增加“f32 / 基线串行”跨会话参考列（3.17–5.43×、均值约 4.77×）并在正文与结论补充精度边界说明；测试数、`make check`、结果校验与 SHA256 校验同步至报告 tex/md/pdf、核心与资料仓库 README/日志。

## 课程总览要求补齐（2026-12-31）

1. **fork 上游 PR**：向核心仓库 fork 来源 `weifengliu-ssslab/Benchmark_SpMV_using_CSR5` 提交 [PR #14](https://github.com/weifengliu-ssslab/Benchmark_SpMV_using_CSR5/pull/14)（open 待审核），改动为新增根目录 `example.mtx`、更新各版本 README 运行路径并修正 “Knights Landing” 拼写，回应上游 issue #2；本机用 CMake + UCRT64 GCC 15.2.0 + OpenMP 验证 `./spmv ../example.mtx` 输出 `Check... PASS!`。同域第三方 `amgcl#327` 已于 2026-12-17 合并，但非 fork 上游，文档始终分别标注。
2. **讨论记录**：新增 `docs/讨论记录.md`，记录选题边界、输入口径、串行 ILP 与调度、guided/float32 取舍、显式 AVX2 gather 未入库原因、PR 策略与复现验收结论。
3. **项目汇报 PPT**：新增 `report/项目汇报_SpMV_CSR.pptx`（8 页：封面、背景、方法与系统结构、实验设置、主结果、Roofline 与 float32、可复现与 PR、结论）；文字与图表口径均取自报告与核心仓库 `results/`，未使用未核实的数字。
4. **报告与答题框同步**：报告封面仓库表与 AI 使用说明第 3 条、`答题框提交内容.txt`、核心仓库 README 同步 PR #14 状态；PR #14 为 open，不写成已合并。

## 提交与规范

- 文档、日志、报告分阶段提交，不一次性堆积；
- 大型矩阵与构建产物不入库；原始计时 CSV、测试输出与图存放在核心仓库 `results/`；
- 三仓库在评分结束前保持 **public**，评分结束后方可转私有；
- 报告正文按课程模板六部分：背景与选题 → 方法与系统结构 → 实验设置 → 结果与分析 → 结论 → AI 使用说明。
