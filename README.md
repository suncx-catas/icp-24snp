English | [中文](README_CN.md)

# A 24-SNP Panel for Industrial Authentication of Coconut Varieties

**Affiliation:** Coconut Research Institute, Chinese Academy of Tropical Agricultural Sciences (CRI-CATAS), Wenchang, Hainan, China  
**Target Journal:** *Industrial Crops and Products* (ICP)  
**Version:** ICP V53.1 (2026-06-18)

## Highlights

- **100% Blind-Test Authentication Accuracy:** Developed from whole-genome resequencing of 310 individuals; a Naive Bayes classifier correctly authenticates all 77 independent blind-test samples (balanced accuracy = 1.00, Wilson 95% CI: 95.3–100%, AUC = 1.00).
- **Non-Random Clustering on Chr5:** 19 of 24 SNPs (79%) cluster on chromosome 5 (*P* = 4.14 × 10⁻¹⁹, binomial test), with 17 SNPs forming a ~6 Mb Core Differentiation Interval (CDI: Chr5:16.2–22.1 Mb; 2.8 SNPs/Mb, 7× genome average).
- **GWAS Colocalization with Pericarp Color:** The Chr5 CDI colocalizes with the strongest genome-wide GWAS signals for pericarp redness (*ABC1K7*, `5:20,259,172` Y→F, −log₁₀*P* = 39.66) and yellowness (*HAP8*, −log₁₀*P* = 10.58).

> ⚠️ **Coordinate under verification — ABC1K7 locus:** The Chr5 ~20 Mb coordinate cited here is under verification and should not be cited as settled. A candidate locus at Chr5 ~44.4 Mb (COCNU_11G011440) is being checked; no conclusion has been reached.

- **Industrial-Ready Cost:** Deployable on KASP or MassARRAY platforms at USD 3–5 per sample for supply chain variety traceability and nursery-stage seedling screening.

## Abstract

Coconut (*Cocos nucifera* L.) cultivars W5 and W6 supply raw materials for food, cosmetics, and biofuel industries, yet no low-cost molecular tool exists to distinguish them in routine supply chain quality control. From whole-genome resequencing of 310 individuals, we developed a 24-SNP authentication panel achieving 100% accuracy across 77 blind-test samples (balanced accuracy = 1.00; 95% Wilson CI: 95.3–100%). Notably, 19 of 24 SNPs (79%) clustered within chromosome 5 (Chr5:16.2–22.1 Mb, *P* = 4.14 × 10⁻¹⁹), overlapping major GWAS signals for pericarp color—*ABC1K7* (−log₁₀*P* = 39.66, redness) and *HAP8* (−log₁₀*P* = 10.58, yellowness). At USD 3–5 per sample on KASP or MassARRAY platforms, this panel enables rapid, cost-effective industrial authentication of coconut raw materials.

## Contents

| Path | Description |
|:-----|:------------|
| `ICP_V53.1.md` | Full manuscript (ICP V53.1) |
| `figures/Fig1.tiff` | Publication-quality Figure 1 |
| `figures/ICP_Fig1_Chr5_GWAS_SNP_CDI.{pdf,png}` | Figure 1: Chr5 GWAS signals, SNP distribution, and CDI colocalization |
| `figures/Fig2.tiff` | Publication-quality Figure 2: 24-SNP panel validation & ROC/AUC |
| `figures/Fig3.tiff` | Publication-quality Figure 3 |
| `figures/ICP_Fig3_CDI_Characterization.{pdf,png}` | Figure 3: Core Differentiation Interval (CDI) characterization |
| `figures/FigS1.tiff` | Publication-quality Supplementary Figure S1 |
| `figures/ICP_FigS1_Population_Structure.{pdf,png}` | Supplementary Figure S1: Population structure |

## Related Repositories (CRI-CATAS Coconut Research Platform)

- [`pbj-abc1k7`](https://github.com/suncx-catas/pbj-abc1k7) — Multi-omics evidence linking *ABC1K7* to defense release and carbon reallocation
- [`hr01-breeding`](https://github.com/suncx-catas/hr01-breeding) — Forward–reverse framework for empirical breeding indicator simplification
- [`fc05-endosperm-atlas`](https://github.com/suncx-catas/fc05-endosperm-atlas) — Multi-tissue metabolome atlas of coconut endosperm
- [`jxb-endo-dev`](https://github.com/suncx-catas/jxb-endo-dev) — Multi-omics dissection of the liquid-to-solid endosperm transition
- [`bmc-endosperm`](https://github.com/suncx-catas/bmc-endosperm) — Transcriptional streamlining and post-transcriptional uncoupling
- [`ptm-align`](https://github.com/suncx-catas/ptm-align) — Cross-species meristem functional alignment framework

## License

MIT License
