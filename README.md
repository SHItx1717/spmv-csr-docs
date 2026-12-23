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
| 向上游 PR（fork 来源 CSR5） | 无 | 核心仓库 fork 来源为 CSR5；该上游外部 PR 长期未合并、维护不活跃，未向其提 PR |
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
│   └── course-task-brief.jpg  # 课程任务说明原件（学习通长图归档）
├── report/
│   ├── project-report.tex     # LaTeX 版（ctexart，Tectonic/xelatex 编译）
│   ├── project-report.md      # Markdown 版（与 tex 双轨同步）
│   └── project-report.pdf     # 编译产物（14 页，6 张图）
└── logs/                      # 运行日志与原始输出备份
```

## P1 基础分加固（2026-12-17）

在主线（串行/OpenMP 优化、6 矩阵基准、4 图、报告）之外，额外完成四项可复现加固，代码与原始数据均在核心仓库：

1. **自动化单元测试**：`tests/test_csr.cpp`（30 项断言，`scripts/run_tests.ps1`），本机 30 checks / 0 failures，输出 `results/test_output.txt`。
2. **STREAM 风格实测带宽**：`tools/bandwidth_bench.cpp`（copy/scale/add/triad，n=2^25，`scripts/run_bandwidth.ps1`）；t=16 triad peak 约 49.9 GB/s，单线程约 22.2 GB/s，数据 `results/bandwidth_*.csv`。
3. **OpenMP 调度策略对比**：`tools/schedule_bench.cpp`（同一朴素内核仅切换 static/dynamic,1/guided，`scripts/run_schedule_bench.ps1`）；dynamic,1 全面最慢，guided 在大矩阵高线程常最快，static 在小矩阵/中线程仍优，数据 `results/bench_schedule_*.csv`。
4. **图表与报告同步**：`scripts/make_figures.py` 生成 6 张图（新增带宽图、调度图，Roofline 参考线改用 STREAM 实测峰值）；报告 tex/md 双轨增补测试、带宽、调度、参考文献并重新编译 PDF。

> 口径提醒：调度对比实验使用不含 4 路累加器的独立朴素内核，其绝对耗时与正式 `omp_static` 优化版不可直接比较；
> STREAM 为连续流式带宽，SpMV 的 37.7–44.4 GB/s 为理论最小流量估算，二者口径不同，报告已严格区分。

## 提交与规范

- 文档、日志、报告分阶段提交，不一次性堆积；
- 大型矩阵与构建产物不入库；原始计时 CSV、测试输出与图存放在核心仓库 `results/`；
- 三仓库在评分结束前保持 **public**，评分结束后方可转私有；
- 报告正文按课程模板六部分：背景与选题 → 方法与系统结构 → 实验设置 → 结果与分析 → 结论 → AI 使用说明。
