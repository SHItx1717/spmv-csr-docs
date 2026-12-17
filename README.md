# SpMV/CSR 课程项目 · 资料仓库

本仓库是《计算机组成与体系结构》课程项目（**题目五 · SpMV/CSR 子题**，具体编号以学习通为准）的**资料仓库**，
存放文档、资料收集、实验日志、数据来源与许可、报告正文与 PDF。
代码与 commit 历史在核心仓库 `https://github.com/SHItx1717/spmv-csr`。

## 三仓库关系

| 仓库 | 地址 | 说明 |
|---|---|---|
| 上游原始仓库（fork 来源） | `https://github.com/weifengliu-ssslab/Benchmark_SpMV_using_CSR5` | MIT License，CSR5 跨平台 SpMV 学术基准（ICS'15），含 CPU AVX2 版本 |
| 核心仓库（代码 + commit 历史，**即上游 fork**） | `https://github.com/SHItx1717/spmv-csr` | public，GitHub 上 fork=True、parent 为上述上游；含串行/OpenMP/优化实现、基准脚本、原始 CSV，完整历史在 `master`；`origin` 指向本仓库，`upstream` 指向原始上游 |
| 资料仓库（文档/资料/日志） | `https://github.com/SHItx1717/spmv-csr-docs` | public，本仓库 |
| 改造前独立备份（非核心） | `https://github.com/SHItx1717/spmv-csr-self` | 原独立核心仓库改名保留的备份，评分以 `spmv-csr` 为准 |
| 向上游 PR | 无 | 可选加分项；当前为自研实现，尚未向上游提交 PR（上游近年维护不活跃） |

> 说明：核心仓库 `spmv-csr` 已在 GitHub 上直接 fork 自上游（fork 关系为仓库级元数据，与分支内容无关），
> 因此不再单列个人 fork 仓库；原 `SHItx1717/Benchmark_SpMV_using_CSR5` 已重命名为 `spmv-csr`（旧 URL 自动重定向）。
> 若后续在学习通/课程群发现老师指定的上游仓库，以指定上游为准，本地代码可平滑迁移。

## 目录结构

```
spmv-csr-docs/
├── README.md
├── docs/
│   ├── 环境记录.md          # 软硬件环境、编译器 flags、实测版本
│   ├── 数据来源与许可.md     # SuiteSparse 矩阵清单、出处、版本、许可
│   └── 实验日志.md          # 按时间记录实验过程、关键数据与决策
├── report/                  # 报告 Markdown / LaTeX / Word / PDF（按课程模板六部分）
└── logs/                    # 运行日志与原始输出备份
```

## 提交与规范

- 文档、日志、报告分阶段提交，不一次性堆积；
- 大型矩阵与构建产物不入库；原始计时 CSV 存放在核心仓库 `results/`；
- 三仓库在评分结束前保持 **public**，评分结束后方可转私有；
- 报告正文按课程模板六部分：背景与选题 → 方法与系统结构 → 实验设置 → 结果与分析 → 结论 → AI 使用说明。
