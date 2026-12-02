# SPQC Hybrid Sampling Framework

面向大规模玻尔兹曼机（BM）/ Ising 模型平衡采样的混合采样框架。

## 核心思路

- **SPQC 快速全局采样**：利用专用量子计算（CIM/SPQC）的快速全局探索
  生成初始 proposal，缩短混合时间
- **Coupled MCMC 精确去偏**：以 Unbiased Coupled MCMC（UCD, ICLR 2020）
  为去偏框架，保证采样无偏
- **KPP 集成**：代码计划集成至 qboson/kaiwu-pytorch-plugin 生态

## 研究背景

大规模 BM / Ising 平衡采样是统计物理与机器学习的共同基础问题。
经典 coupled MCMC 的 meeting time 在高维、强耦合场景下过长；
SPQC 真机可提供快速全局采样 proposal，有望显著缩短 meeting time。

## 课题指定文献

| 文献 | 来源 | 作用 |
|---|---|---|
| Unbiased Coupled MCMC (UCD) | ICLR 2020 | 去偏框架 |
| Local Mode Init | ICML 2023 | 初始化策略 |
| PTT | ICLR 2025 | 并行温度采样 |
| LSB | arXiv:2512.02323 | 新方法参考 |
| CIM 采样 | PRR 2022 | 光量子采样基线 |
| 噪声注入 Ising 机 | Nat. Commun. 2022 | 量子 Ising 采样 |

## Roadmap

- [ ] 文献精读与方案细化
- [ ] 基线复现（UCD / PT / CIM 采样）
- [ ] SPQC proposal 混合采样器原型
- [ ] 百 / 千 / 万比特规模实验（5 基线 × 4 指标）
- [ ] KPP 集成与 PR

## 资质

- 玻色量子 · 量子算法开发者考核 ✔ / 量子AI开发者认证 ✔
- 真机算力配额：SPQC-550 × 17、SPQC-1000 × 1
 
