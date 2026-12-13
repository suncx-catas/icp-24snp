[English](README.md) | 中文

# 面向椰子工业原料品种鉴定的 24-SNP 分子标记面板

**单位：** 中国热带农业科学院椰子研究所（CRI-CATAS），海南文昌  
**目标期刊：** *Industrial Crops and Products*（ICP）  
**版本：** ICP V53.1（2026-06-18）

> ⚠️ **坐标待核实——ABC1K7 位点：** 本文引用的 Chr5 约 20 Mb 坐标正在核实中，不应作为定论引用。Chr5 约 44.4 Mb 处有一候选位点（COCNU_11G011440）正在核查，尚未得出结论。

## 核心亮点

- **验证准确率**：基于椰子全基因组重测序数据构建 24-SNP 面板（采样 310 份；已对账子集为训练 213 + 正式验证 12 + PCA 离群 65 = 290 份，另 20 份去向未记录、待对账），朴素贝叶斯分类器在 77 份验证样本上全部判对（平衡准确率 = 1.00，Wilson 95% CI：95.3–100%，AUC = 1.00）。注意：77 份含第一轮验证重复使用的 12 份 + 65 份 PCA 离群样本（W5 10 + W6 67），并非完全独立盲测。
- **第 5 染色体分布**：24 个 SNP 中有 19 个（79%）位于 Chr5，其中 17 个在 ~6 Mb 的核心分化区间内（CDI-panel：Chr5:16.2–22.1 Mb，密度 2.8 SNPs/Mb），另 2 个在 Chr5:45.5–55.6 Mb。（此前“7 倍密度富集”与二项富集 P 值说法已撤回：密度分母用错，且二项零假设对主动筛选、强连锁的位点不成立。）
- **与果皮色泽 GWAS 主效位点共定位**：Chr5 CDI-panel 直接覆盖控制果皮红度的全基因组最强 GWAS 信号 *ABC1K7*（`5:20,259,172` Y→F 错义突变，−log₁₀*P* = 39.66）以及控制黄度的 *HAP8*（−log₁₀*P* = 10.58）。
- **低成本工业化落地**：适配 KASP 或 MassARRAY 平台，单样本检测成本仅 3–5 美元，可用于原料采购溯源与苗期杂苗早期剔除。

## 摘要

文椰 5 号（W5）与文椰 6 号（W6）是食品、化妆品和生物能源领域的重要椰子品种，但供应链质控长期缺乏低成本的分子鉴别工具。本研究基于全基因组重测序数据开发了 24-SNP 品种鉴定面板（采样 310 份，已对账子集 290 份，20 份待对账），在 77 份验证样本（12 份重复使用 + 65 份 PCA 离群）中全部判对（平衡准确率 = 1.00；95% Wilson CI：95.3–100%）。24 个位点中 19 个（79%）位于第 5 染色体，其中 17 个在 16.2–22.1 Mb 区间（CDI-panel）内，并与果皮色泽 GWAS 主效位点 *ABC1K7*（−log₁₀*P* = 39.66）和 *HAP8*（−log₁₀*P* = 10.58）共定位。该面板在 KASP / MassARRAY 平台上单样本成本仅 3–5 美元，为椰子工业供应链提供了快速精准的品种鉴定方案。

## 仓库目录

| 路径 | 说明 |
|:-----|:-----|
| `ICP_V53.1.md` | 论文完整手稿（ICP V53.1） |
| `figures/Fig1.tiff` | 出版级 Figure 1 |
| `figures/ICP_Fig1_Chr5_GWAS_SNP_CDI.{pdf,png}` | Figure 1：Chr5 GWAS 信号、SNP 分布与 CDI-panel 共定位 |
| `figures/Fig2.tiff` | 出版级 Figure 2：24-SNP 面板盲测验证与 ROC/AUC |
| `figures/Fig3.tiff` | 出版级 Figure 3 |
| `figures/ICP_Fig3_CDI_Characterization.{pdf,png}` | Figure 3：核心分化区间（CDI-panel）特征解析 |
| `figures/FigS1.tiff` | 出版级补充图 S1 |
| `figures/ICP_FigS1_Population_Structure.{pdf,png}` | 补充图 S1：群体遗传结构 |

## 相关研究仓库（中国热科院椰子研究所研究平台）

- [`pbj-abc1k7`](https://github.com/suncx-catas/pbj-abc1k7) — *ABC1K7* 调控椰子驯化防御释放与碳重分配的多组学证据
- [`hr01-breeding`](https://github.com/suncx-catas/hr01-breeding) — 椰子育种经验指标简化的正向–反向多组学验证框架
- [`fc05-endosperm-atlas`](https://github.com/suncx-catas/fc05-endosperm-atlas) — 椰子液/固胚乳多组织发育代谢图谱
- [`jxb-endo-dev`](https://github.com/suncx-catas/jxb-endo-dev) — 椰子胚乳液态向固态发育转变的多组学解析
- [`bmc-endosperm`](https://github.com/suncx-catas/bmc-endosperm) — 椰子胚乳驯化中的转录精简与转录后解偶联
- [`ptm-align`](https://github.com/suncx-catas/ptm-align) — 椰子初生加厚分生组织跨物种功能对齐框架

## 数据获取

本仓库仅含手稿与图文件；基因分型数据、分析脚本与补充材料（包括表 S2 与补充软件 S1）不在本仓库内，尚待存入。2026-12-13 经提交者 NCBI Submission Portal 账号核实：BioProject PRJNA1477953（"Transcriptomic profiling of coconut endosperm development across three cultivars reveals decanalization of flavonoid pathway during dwarf cultivar domestication"）为作者上传的 RNA-seq 数据——27 个样本（W5/W6/CK × TP1/TP2/TP3 × 3 个生物学重复；NovaSeq 6000 双端 150 bp，约 6 Gb/样本；BioSample SAMN60825199–SAMN60825225；SRA run SRR39650742–SRR39650768）——目前处于 embargo 状态（to be released），计划 2027-12-31 公开释放；在此之前公开检索不到属正常。PRJNA1477953 为 RNA-seq 登录号，并非全基因组重测序登录号；手稿此前将重测序数据归于此号的说法错误，已更正，重测序数据登录号待补。

## 许可协议

MIT License
