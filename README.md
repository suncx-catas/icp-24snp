English | [中文](README_CN.md)

# A 24-SNP Panel for Industrial Authentication of Coconut Varieties

**Affiliation:** Coconut Research Institute, Chinese Academy of Tropical Agricultural Sciences (CRI-CATAS), Wenchang, Hainan, China  
**Target Journal:** *Industrial Crops and Products* (ICP)  
**Version:** ICP V53.1 (2026-06-18)

## Highlights

- **Validation Accuracy:** Developed from whole-genome resequencing data (310 individuals sampled; accounted subsets sum to 290—213 training + 12 formal validation + 65 PCA-outlier—with 20 samples' disposition undocumented and to be reconciled); a Naive Bayes classifier correctly classified all 77 validation samples (balanced accuracy = 1.00, Wilson 95% CI: 95.3–100%, AUC = 1.00). Note: the 77 include 12 samples reused from an earlier validation round plus 65 PCA-outlier samples (10 W5 + 67 W6), so this is not a fully independent blind test.
- **Chr5 Distribution:** 19 of 24 SNPs (79%) are located on chromosome 5, with 17 SNPs within a ~6 Mb Core Differentiation Interval (CDI-panel: Chr5:16.2–22.1 Mb; 2.8 SNPs/Mb) and 2 at Chr5:45.5–55.6 Mb. (Earlier claims of seven-fold density enrichment and a binomial enrichment P value are withdrawn: the density denominator was mistaken and the binomial null does not hold for actively selected, linked SNPs.)
- **GWAS Colocalization with Pericarp Color:** The Chr5 CDI-panel colocalizes with the strongest genome-wide GWAS signals for pericarp redness (*ABC1K7*, `5:20,259,172` Y→F, −log₁₀*P* = 39.66) and yellowness (*HAP8*, −log₁₀*P* = 10.58).

> ⚠️ **Coordinate under verification — ABC1K7 locus:** The Chr5 ~20 Mb coordinate cited here is under verification and should not be cited as settled. A candidate locus at Chr5 ~44.4 Mb (COCNU_11G011440) is being checked; no conclusion has been reached.

- **Industrial-Ready Cost:** Deployable on KASP or MassARRAY platforms at USD 3–5 per sample for supply chain variety traceability and nursery-stage seedling screening.

## Abstract

Coconut (*Cocos nucifera* L.) cultivars W5 and W6 supply raw materials for food, cosmetics, and biofuel industries, yet no low-cost molecular tool exists to distinguish them in routine supply chain quality control. From whole-genome resequencing data (310 individuals sampled; accounted subsets sum to 290, with 20 samples to be reconciled), we developed a 24-SNP authentication panel that correctly classified all 77 validation samples (12 reused from an earlier round + 65 PCA-outlier samples; balanced accuracy = 1.00; 95% Wilson CI: 95.3–100%). Nineteen of 24 SNPs (79%) are located on chromosome 5, 17 of them within Chr5:16.2–22.1 Mb (CDI-panel), overlapping major GWAS signals for pericarp color—*ABC1K7* (−log₁₀*P* = 39.66, redness) and *HAP8* (−log₁₀*P* = 10.58, yellowness). At USD 3–5 per sample on KASP or MassARRAY platforms, this panel enables rapid, cost-effective industrial authentication of coconut raw materials.

## Contents

| Path | Description |
|:-----|:------------|
| `ICP_V53.1.md` | Full manuscript (ICP V53.1) |
| `figures/Fig1.tiff` | Publication-quality Figure 1 |
| `figures/ICP_Fig1_Chr5_GWAS_SNP_CDI.{pdf,png}` | Figure 1: Chr5 GWAS signals, SNP distribution, and CDI-panel colocalization |
| `figures/Fig2.tiff` | Publication-quality Figure 2: 24-SNP panel validation & ROC/AUC |
| `figures/Fig3.tiff` | Publication-quality Figure 3 |
| `figures/ICP_Fig3_CDI_Characterization.{pdf,png}` | Figure 3: Core Differentiation Interval (CDI-panel) characterization |
| `figures/FigS1.tiff` | Publication-quality Supplementary Figure S1 |
| `figures/ICP_FigS1_Population_Structure.{pdf,png}` | Supplementary Figure S1: Population structure |

## Related Repositories (CRI-CATAS Coconut Research Platform)

- [`pbj-abc1k7`](https://github.com/suncx-catas/pbj-abc1k7) — Multi-omics evidence linking *ABC1K7* to defense release and carbon reallocation
- [`hr01-breeding`](https://github.com/suncx-catas/hr01-breeding) — Forward–reverse framework for empirical breeding indicator simplification
- [`fc05-endosperm-atlas`](https://github.com/suncx-catas/fc05-endosperm-atlas) — Multi-tissue metabolome atlas of coconut endosperm
- [`jxb-endo-dev`](https://github.com/suncx-catas/jxb-endo-dev) — Multi-omics dissection of the liquid-to-solid endosperm transition
- [`bmc-endosperm`](https://github.com/suncx-catas/bmc-endosperm) — Transcriptional streamlining and post-transcriptional uncoupling
- [`ptm-align`](https://github.com/suncx-catas/ptm-align) — Cross-species meristem functional alignment framework

## Data Availability

This repository contains only the manuscript and figure files; genotyping data, analysis scripts, and supplementary materials (including Table S2 and Supplementary Software S1) are not in this repository and remain to be deposited. Verified on 2026-12-13 via the submitter's NCBI Submission Portal account: BioProject PRJNA1477953 ("Transcriptomic profiling of coconut endosperm development across three cultivars reveals decanalization of flavonoid pathway during dwarf cultivar domestication") is the authors' RNA-seq dataset — 27 samples (W5/W6/CK × TP1/TP2/TP3 × three biological replicates; NovaSeq 6000, paired-end 150 bp, ~6 Gb per sample; BioSample SAMN60825199–SAMN60825225; SRA runs SRR39650742–SRR39650768) — currently under embargo (status: to be released) with a scheduled public release date of 2027-12-31, so its absence from public NCBI search until that date is expected. PRJNA1477953 is an RNA-seq accession, not a whole-genome resequencing accession; the manuscript's earlier attribution of the resequencing data to this accession was incorrect and has been corrected, and the resequencing accession remains to be supplied.

## License

MIT License
