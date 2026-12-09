# When Prefix Caching Does Nothing

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24986227.svg)](https://doi.org/10.5281/zenodo.24986227)

**Measurement and repair of batching-level redundancy in LLM serving**

> 状态：**骨架（scaffold）**，尚未投稿。论文正文待填。
> 本仓库公开的目的是提供**可复现的测量**与**可引用的时间戳**，不是宣称 SOTA。

---

## 一句话

在真实 agent 负载下，上游前缀缓存的收益已被吃满（实测比值 **B/A = 0.99–1.01，即 inert**）；
剩余冗余不在"前缀维"而在**批维**与**分支维**，需要折叠/并行而非缓存。
我们在 Qwen3.5-0.8B / 1.5B / 3B（W7900 / ROCm 7.2.4 / Q8 KV）上量化这两条路径。

---

## 主要结论（全部可复跑，数字来源见 `evidence/`）

| # | 结论 | 数字 | 出处 |
|---|---|---|---|
| 1 | 原生前缀缓存在该负载下近乎无效 | B/A = **0.99–1.01** | `evidence/README.md#coldbatch` |
| 2 | 冷批折叠（批维） | N=16 → **7.44×** | 同上 |
| 3 | 折叠跨模型（纯 attention 架构） | 1.5B **1.79×** / 3B **2.05×** | 同上 |
| 4 | 分支并行（分支维） | K=32 → **8.16×** | `evidence/README.md#fork` |
| 5 | 分支并行随上下文增长 | 4.28× (8K) → 6.43× (32K) → 7.88× (128K) | 同上 |
| 6 | 分支并行跨模型 | 0.8B 9.59× / 1.5B 10.51× / 3B 12.16× | 同上 |
| 7 | 重复性 | 3 次重复方差 **≤ 1.9%** | 同上 |
| 8 | 精确层逐字节一致 | **4/4** | `evidence/README.md#lossy` |
| 9 | 契约式降级 | 强制失配 → **24/24 FAILSAFE**，降级全量 prefill，不崩溃 | `evidence/README.md#contract` |
| 10 | 契约开销 | **≤ 2.5%** | 同上 |

## 诚实负结果（单列一节，见论文 §Negative Results）

- 有损后端在某些路径上**静默空操作**（判定须看 checkpoint 字节数，不能 grep 日志）
- 指纹 `rel=0` 仍**漂移**
- 契约**只防损坏，不防漂移**
- 任意边界前缀复用只值 **2.9%**（真实 ShareGPT trace，16-token 块）
- 有损路径 **−24.5%** 但**更慢**且 **3/4 漂移**

---

## 仓库结构

```
paper/          LaTeX 源码与图表（正文待填）
  main.tex
  references.bib
  figures/
evidence/       论文引用的实验证据索引（只放被引用的，不放原始日志）
```

> 发布流程与脱敏规范维护在主项目私有仓库，**不放入本仓库**
> （规范文档本身包含敏感模式示例，公开即自泄）。

## 复现

论文引用的是外部证据包，位于主项目仓库（私有）。本仓库提供：
- 每张图/表到证据文件的**映射**（`evidence/README.md`）
- 复跑所需的**脚本与参数**（`paper/` 与 `evidence/`）
- 硬件的**型号与版本**（见论文 §Setup）

> 模型权重不入库。Qwen3.5-0.8B 使用 `unsloth/Qwen3.5-0.8B-GGUF`
> （sha256 `bd258782…`）；具体 pin 见证据包。

## 作者

**江霖膳**（Jiang, Linshan）— Independent Researcher
GitHub: [@ListenJ](https://github.com/ListenJ)

> 学术署名使用汉语拼音 `Jiang, Linshan`（Zenodo/DOI 记录同此），
> 中文名「江霖膳」保留于本 README 与论文致谢。
> `ListenJ` 仅为 GitHub 账号名，不作为 DOI 署名。

## 引用

**Concept DOI（引用全部版本，推荐）**：`10.5281/zenodo.24986227`
**Version DOI（v0.1.0 快照）**：`10.5281/zenodo.24986228`

```bibtex
@software{jiang_prefix_cache_2026,
  author    = {Jiang, Linshan},
  title     = {When Prefix Caching Does Nothing: Measurement and Repair of
               Batching-Level Redundancy in LLM Serving},
  year      = {2026},
  publisher = {Zenodo},
  version   = {0.1.0},
  doi       = {10.5281/zenodo.24986227},
  url       = {https://github.com/ListenJ/omni-cache-paper}
}
```

> 论文正文请引用 **Concept DOI**（`...24986227`），它始终解析到最新版本；
> 引用具体快照时用 Version DOI（`...24986228`）。

## 许可

- 论文正文与图表：**CC BY 4.0**（见 `LICENSE`）
- 实验脚本：**Apache-2.0**（见 `LICENSE-CODE`）

## 联系

Issues 优先。本仓库不接受论文代写或投稿代理请求。
