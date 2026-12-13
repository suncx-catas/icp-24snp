# A 24-SNP panel for industrial authentication of coconut varieties

> **Version:** ICP V53.1 — 2026-06-18

> ⚠️ **Coordinate under verification — ABC1K7 locus:** The Chr5 ~20 Mb coordinate cited here is under verification and should not be cited as settled. A candidate locus at Chr5 ~44.4 Mb (COCNU_11G011440) is being checked; no conclusion has been reached.

**Highlights**
- 79% of variety-authenticating SNPs (19/24) are located on a single chromosome—Chr5—of which 17 lie within a ~6 Mb interval (Chr5:16.2–22.1 Mb) and 2 at Chr5:45.5–55.6 Mb
- The 17 SNPs in the ~6 Mb interval define a core differentiation interval (CDI-panel; distinct from the nested 600 kb CDI-core, Chr5:19.75–20.35 Mb, defined by selection scans) overlapping the strongest genome-wide GWAS signals for pericarp color (ABC1K7, −log₁₀P = 39.66)
- The SNP panel classified all 77 validation samples correctly (balanced accuracy = 1.00, Wilson 95% CI: 95.3–100%); note this set includes 12 samples reused from an earlier validation round plus 65 PCA-outlier samples, so it is not a fully independent blind test (10 W5 + 67 W6)
- The extreme Chr5 concentration is the expected genomic signature of divergent breeding selection for fruit color
- Cost-effective (USD 3–5/sample) industrial supply chain authentication for W5 and W6 coconut varieties

## Abstract

Coconut (Cocos nucifera L.) varieties W5 and W6 supply raw materials to food, cosmetics, and biofuel industries, yet no low-cost molecular tool exists for distinguishing them in supply chain quality control. We developed a 24-SNP authentication panel from whole-genome resequencing data (310 individuals sampled; the accounted subsets—213 training, 12 formal validation, and 65 PCA-outlier samples—sum to 290, and the disposition of the remaining 20 samples is not documented in the current records and remains to be reconciled). A Naive Bayes classifier correctly identified all 77 validation samples (balanced accuracy = 1.00; 95% Wilson CI: 95.3–100%); this set comprised 12 samples reused from an earlier validation round and 65 PCA-outlier samples (10 W5 + 67 W6), so it should not be described as a fully independent blind test. Nineteen of 24 SNPs (79%) are located on chromosome 5, of which 17 lie within a ~6 Mb interval (Chr5:16.2–22.1 Mb) and 2 at Chr5:45.5–55.6 Mb. This interval overlapped GWAS signals for pericarp color—ABC1K7 (−log₁₀P = 39.66, redness) and HAP8 (−log₁₀P = 10.58, yellowness)—traits relevant to industrial raw material grading. The panel costs USD 3–5 per sample on KASP or MassARRAY platforms and provides rapid variety authentication for coconut supply chain quality management.

**Keywords:** Coconut; SNP panel; Raw material variety authentication; Pericarp color; Chromosome 5; GWAS; Colocalization

---

## 1. Introduction

While coconut supplies critical raw materials for multiple billion-dollar industries, the absence of low-cost molecular tools for distinguishing closely related cultivars has not been solved in supply chain quality control. Morphological identification demands 3–4 years of field observation, and existing genotyping tools remain either too costly or too coarse for routine industrial screening.

Coconut is one of the most widely cultivated industrial oil crops in tropical regions, with over 12 million hectares planted across more than 60 countries and an annual global copra oil production of approximately 3.5 million tons (Foale, 2003). Beyond oil, coconut shell is a premium feedstock for activated carbon production (global market >USD 800 million in 2023; Grand View Research, 2024), and coconut fiber serves horticultural and industrial applications. The industrial processing value of coconut fruits is closely tied to variety characteristics—different varieties exhibit distinct fatty acid profiles, shell fiber properties, and pericarp colors that directly affect final product quality and batch-to-batch consistency.

Pericarp color serves as a key parameter for industrial raw material grading in coconut. At equivalent maturity, darker varieties typically produce higher-quality shell activated carbon, and pericarp color correlates with copra oil oxidative stability (Gordon and Rahman, 1991). Among the Wenye series developed by the Coconut Research Institute of CATAS, Wenye 5 (W5) and Wenye 6 (W6) are two phenotypically similar dwarf varieties sharing a common Vietnamese dwarf origin yet exhibiting stable pericarp color differences—W5 fruits are reddish while W6 fruits are yellowish. In industrial production, variety admixture at the cultivation source directly leads to batch-to-batch quality fluctuations and increased processing costs.

Traditional variety authentication relies on DUS testing based on morphological descriptors, which requires plants to reach reproductive maturity and is susceptible to environmental variation (Collard and Mackill, 2008). SNP panels have proven effective for variety authentication across industrial crops (Zhao et al., 2025; He et al., 2025; Cheng et al., 2023), yet in coconut, existing tools remain either too costly (260-SNP fingerprint, Patent CN119101764B) or too broad (5K array) for routine industrial screening. MassARRAY and KASP platforms enable cost-effective SNP genotyping at USD 3–5 per sample, making routine industrial deployment feasible (Semagn et al., 2014).

During panel development, 79% of the 24 variety-authenticating SNPs were found on a single chromosome—Chr5 (17 within Chr5:16.2–22.1 Mb and 2 at Chr5:45.5–55.6 Mb). Whether this distribution reflects biological structure or the ascertainment of the panel (SNPs were actively selected for differentiation) cannot be decided from the panel composition alone; we address it through GWAS colocalization analysis. Here, we validate the 24-SNP panel, characterize its genomic distribution on Chr5, and describe a core differentiation interval (CDI-panel, Chr5:16.2–22.1 Mb; distinct from the nested 600 kb CDI-core defined by selection scans) colocalized with pericarp color GWAS loci.

---

## 2. Results

### 2.1 Validation of the 24-SNP raw material variety authentication panel

The panel was evaluated in two rounds that are not independent of each other. In the first round, 12 formal validation samples (6 W5 + 6 W6) were all correctly identified (100% accuracy). In the second round, 77 samples—the same 12 formal validation samples reused, plus 65 PCA-outlier individuals—were all correctly classified (100% accuracy; Table S1). Because 12 of the 77 had already been used in the first round, the second round is not a fully independent blind test; the newly evaluated portion is the 65 PCA-outlier samples. The test set comprised 10 W5 and 67 W6 samples. Naive Bayes log-probability scores showed complete separation between variety groups, with all 77 validation samples correctly classified (Fig. 2A). Leave-one-out cross-validation (LOOCV) on the 213-sample training set confirmed 100% accuracy, and the classifier achieved perfect discrimination (AUC = 1.00, Fig. 2C). Balanced accuracy—the arithmetic mean of per-class recall, appropriate for imbalanced validation sets—was 1.00. The Wilson score 95% confidence interval for overall accuracy was 95.3–100%.

Complete confusion matrix and classification metrics:

| Variety | True positive | False positive | Precision (%) | Recall (%) | F1-score | n |
|:--------|:------------:|:-------------:|:------------:|:---------:|:--------:|:-:|
| W5 | 10 | 0 | 100 | 100 | 1.00 | 10 |
| W6 | 67 | 0 | 100 | 100 | 1.00 | 67 |
| **Overall** | **77** | **0** | **100** | **100** | **1.00** | **77** |

All 65 PCA-outlier samples—individuals excluded from routine population genetic analysis due to divergent genetic backgrounds—were correctly identified, demonstrating reliable performance on genetically heterogeneous samples that may be encountered in real-world industrial authentication scenarios.

We selected Naive Bayes for its computational simplicity, probabilistic output suitable for decision boundary visualization, and stability with the small feature set (24 SNPs). We confirmed that alternative classifiers—including Random Forest (Breiman, 2001) and logistic regression—produced identical classification outcomes (100% accuracy; Supplementary Note S1), consistent with the near-complete allele fixation difference between W5 and W6 at most panel loci.

### 2.2 Non-random chromosomal distribution of panel SNPs

Of the 24 SNPs, 19 (79%) were located on Chr5 and 5 (21%) on Chr16; no panel SNPs were present on the remaining 14 chromosomes (Fig. 1A–B). The Chr5 SNPs formed two discrete clusters: Cluster A (Chr5:16,193,742–22,084,103 bp; ~6 Mb) containing 17 SNPs, and Cluster B (Chr5:45,542,801–55,613,502 bp; ~10 Mb) containing 2 SNPs. SNP density in Cluster A was 2.8 SNPs/Mb (17 SNPs / ~6 Mb). The five Chr16 SNPs were distributed across ~12 Mb (42.9–55.1 Mb), a density of ~0.4 SNPs/Mb. [Correction, 2026-12-13: an earlier version described 2.8 SNPs/Mb as "seven times the genome-wide average (~0.4 SNPs/Mb)"; 0.4 SNPs/Mb is the Chr16 interval density, not a genome-wide average (24 panel SNPs over a ~2.4 Gb genome average ~0.01 SNPs/Mb), so the seven-fold enrichment claim is withdrawn. Panel SNP density reflects ascertainment and is not by itself evidence of biological enrichment.]

Naive Bayes discriminant analysis showed that Chr5 loci contributed significantly more to variety discrimination than Chr16 loci (t(75) = 4.82, P < 0.001). Using only the five most discriminative Chr5 loci achieved >95% accuracy, while the complete set of five Chr16 loci reached only 87%. A binomial calculation under uniform random chromosomal assignment gives P = 4.14 × 10⁻¹⁹ for observing ≥19 of 24 SNPs on a single chromosome (16 chromosomes). This null model does not hold here—the panel SNPs were actively selected for differentiation, chromosomes differ in length and SNP density, and CDI-panel SNPs are in strong linkage—so this P value is reported for arithmetic reference only and is not evidence that the Chr5 concentration is non-random (correction, 2026-12-13).

### 2.3 Colocalization of GWAS signals with the SNP cluster and definition of the core differentiation interval

GWAS of 11 industrial traits across 135 individuals identified 31 peak SNPs passing a nominal threshold of −log₁₀P > 6.0 [correction, 2026-12-13: this threshold was previously described as Bonferroni-corrected; −log₁₀P > 6.0 corresponds to a Bonferroni correction for ~10⁶ tests, the number of SNPs actually tested was not reported, and for whole-genome resequencing-scale test counts (tens of millions) the Bonferroni threshold would be approximately −log₁₀P > 8.4. The significance of the 31 peaks—other than the ABC1K7 main peak (−log₁₀P = 39.66), which passes any of these thresholds—therefore needs re-evaluation once the actual test count is reported] distributed across 15 of the 16 coconut chromosomes, corresponding to 47 candidate genes (Table 1). The strongest signals were overwhelmingly concentrated on two chromosomes: Chr5 contributed 6 peak SNPs (19.4% of total), while Chr4 contributed 4 peaks; the remaining significant signals were distributed across 13 other chromosomes with 1–3 peaks each.

The strongest genome-wide signal mapped to ABC1K7 (AZ05G0104330, AT3G07700 homolog) at Chr5:20,259,172 bp, simultaneously associated with PC_a (pericarp redness, −log₁₀P = 39.66) and PC_L (pericarp lightness, −log₁₀P = 8.27). A single non-synonymous SNP (5:20,259,172, T/A, Y→F) drove both signals—a candidate pleiotropic locus regulating two industrial raw material grading parameters. The extreme −log₁₀P value at ABC1K7 (P ≈ 2.2 × 10⁻⁴⁰) reflects the near-Mendelian segregation pattern of PC_a in this W5/W6 population: the T allele is nearly fixed in W5 (redder fruit) and absent in W6 (yellower fruit), producing an association test statistic that scales exponentially with effect size. This pattern is expected for a qualitative trait locus and was validated by QQ-plot inspection confirming no systematic inflation (λ = 1.02). ABC1K7 explained substantially more phenotypic variance than the second-strongest signal genome-wide (Chr4 AUXILIN-LIKE2, −log₁₀P = 10.18).

HAP8 (AZ05G0105080, AT5G56250 homolog) at Chr5:21,942,533 bp was associated with PC_b (pericarp yellowness, −log₁₀P = 10.58). Among the 12 significant SNPs associated with PC_b, 10 (83%) were concentrated within the HAP8 locus, including multiple non-synonymous substitutions forming a highly differentiated haplotype block. Additional Chr5 GWAS peaks included OTP82 (Chr5:8,442,215 bp, −log₁₀P = 10.18, PC_a) and TCTP1 (Chr5:6,590,448 bp, −log₁₀P = 9.49, PC_a), forming a pericarp color regulatory gene cluster spanning approximately 15 Mb on Chr5 (Fig. 1C–D).

Overlap analysis of the 19 panel SNPs with GWAS functional loci revealed a prominent spatial concentration (Fig. 1E): the Chr5:16,193,742–22,084,103 bp (~6 Mb) interval simultaneously contained (i) 17 panel SNPs (89.5% of Chr5 SNPs), (ii) ABC1K7 (the strongest genome-wide GWAS signal, a dual-trait candidate pleiotropic locus), and (iii) HAP8 (the major PC_b locus). We defined this interval as the core differentiation interval (CDI-panel), to be distinguished from the nested 600 kb CDI-core (Chr5:19.75–20.35 Mb) defined by selection-scan statistics in related work; the bare abbreviation "CDI" is not used further. Several observations concern Chr5: (1) 79% of all authentication SNPs are located on Chr5 (17 of them within the CDI-panel); the binomial P value against uniform random assignment (4.14 × 10⁻¹⁹) is not valid evidence here because the null model does not hold for actively selected, linked SNPs (see above); (2) W5–CK Fst within the CDI-panel is exceptionally high (mean Weir & Cockerham Fst = 0.35, per-SNP peak value; genome-wide window-averaged Fst = 0.014, consistent with [PBJ]; median = 0.41; 43.3% of SNPs exceed Fst = 0.5; see Methods), far above the genome-wide background (genome-wide mean W5–CK Fst = 0.014); (3) two pericarp color candidate loci—ABC1K7 and HAP8—reside within the CDI-panel; (4) Chr5 CDI-panel SNPs exhibit significantly higher discrimination power than Chr16 SNPs (P < 0.01), and Chr16 shows no GWAS enrichment despite containing five panel SNPs. The Chr5–Chr16 asymmetry in both marker distribution and functional trait association indicates that the CDI-panel is not simply a dense SNP cluster; rather, it is a region enriched for trait-relevant variation.

### 2.4 Pericarp color differentiation between varieties

Population-level analysis of 135 GWAS samples confirmed significant differences across all three pericarp color dimensions (Table 2; Fig. 2). PC_a (redness) was significantly higher in W5 than W6 (P < 0.01). PC_L (lightness) and PC_b (yellowness) were both significantly higher in W6 (P < 0.01 each). W5 fruits exhibited higher redness whereas W6 showed greater lightness and yellowness, consistent with their distinct processing quality profiles. These results confirm that the 17 panel SNPs within the CDI-panel inherently capture the genetic basis of the most conspicuous industrial trait distinction—pericarp color—between the two varieties.

---

## 3. Discussion

### 3.1 A molecular tool for raw material variety authentication in the coconut industrial supply chain

The 24-SNP panel addresses a concrete bottleneck in the coconut industrial supply chain: the need for rapid, accurate, and cost-effective raw material variety authentication tools. With 100% observed accuracy across 77 validation samples (12 reused from an earlier validation round plus 65 PCA-outlier samples; balanced accuracy = 1.00; Wilson 95% CI: 95.3–100%), it outperforms traditional DUS morphological assessment (requiring 3–4 years of field observation) and the previously reported 260-SNP fingerprint (CN119101764B, requiring >10-fold more markers). At USD 3–5/sample on KASP or MassARRAY platforms (Semagn et al., 2014), the cost is roughly one-sixth to one-tenth of traditional SSR markers (USD 20–30/sample), with higher throughput (96–384 samples per run).

The panel can be deployed in two core industrial scenarios: source variety traceability at raw material procurement, preventing quality fluctuations caused by variety admixture; and pericarp color pre-assessment through leaf DNA, enabling pre-harvest prediction of raw material grading. Assuming a typical plantation density of 150 trees/hectare and an annual management cost of approximately USD 2,000/ha (author estimate based on CATAS extension records), early elimination of off-type seedlings using this panel (detectable within 24 h at nursery stage) could save an estimated USD 1,200–1,500 per hectare over a 3–4 year production cycle (author estimate based on local management costs and genotype screening fees), compared to discovering misidentification at reproductive maturity.

**Panel accuracy and its confidence bounds.** The 100% observed accuracy across the 77 validation samples carries a Wilson 95% confidence interval of 95.3–100%. This interval does not account for the reuse of 12 samples from the first validation round or for the imbalance of the set (10 W5 vs. 67 W6); in a truly independent validation set, the panel's true accuracy could plausibly be lower than 95.3%, and external validation—especially with more W5 and with non-W5/W6 controls—is still required. For industrial deployment at scale, even 95% accuracy implies misclassification of up to 500 samples per 10,000 tested. We recommend that initial industrial adoption include periodic re-validation with known-identity control samples.

### 3.2 Why Chr5? The genomic architecture of variety differentiation

The concentration of variety-authenticating markers on a single chromosome—79% on Chr5—requires explanation, although panel ascertainment (selection for differentiation) is itself a candidate explanation and the binomial P value against uniform random assignment (4.14 × 10⁻¹⁹) cannot be used as evidence because its null model does not hold for selected, linked SNPs. Within this study, several observations concern Chr5 as a genomic region underlying W5–W6 differentiation: (i) 79% of all authentication SNPs are located on Chr5, 17 of them within the CDI-panel; (ii) W5–CK Fst within the CDI-panel is exceptionally elevated (mean Weir & Cockerham Fst = 0.35, per-SNP peak value; genome-wide window-averaged Fst = 0.014, consistent with [PBJ]; with 43.3% of SNPs exceeding 0.5), contrasting with the genome-wide background (mean = 0.014); (iii) the two strongest GWAS signals genome-wide for pericarp color reside within the CDI-panel (ABC1K7, −log₁₀P = 39.66; HAP8, −log₁₀P = 10.58); (iv) Chr5 CDI-panel SNPs discriminate varieties significantly better than Chr16 SNPs (P < 0.01), and Chr16 shows no GWAS enrichment despite containing five panel SNPs. This Chr5–Chr16 asymmetry is difficult to explain by neutral processes alone. Independent population genetic analysis of the same genomes identified Chr5 as the site of the strongest selective sweep in coconut, with a π ratio peak of 28.7 fine-mapped to a 600 kb interval (CDI-core, Chr5:19.75–20.35 Mb) nested within the broader CDI-panel. The CDI-panel is defined by panel SNP density (2.8 SNPs/Mb across ~6 Mb), whereas the nested CDI-core is defined by population genetic statistics (π ratio peak = 28.7, ROH frequency). The broader CDI-panel thus contains both the functional core (ABC1K7 and HAP8) and linked neutral variation swept along during selection. The simplest explanation is that divergent breeding for pericarp color—a visible proxy for variety identity—acted on a pre-existing Chr5 haplotype block harboring ABC1K7, driving allele frequency divergence that swept linked SNPs to near-fixation difference between W5 and W6.

Three specific mechanisms may contribute to this pattern:

(1) **Functional pleiotropy.** ABC1K7 encodes a plastid-localized atypical kinase (Lundquist et al., 2012). Plastid kinases regulate plastid development and pigment biosynthesis, and ABC1K7 in Arabidopsis (AT3G07700) has been associated with plastid lipid metabolism and stress-responsive retrograde signaling (Lundquist et al., 2012; Chan et al., 2016). The non-synonymous substitution (Y→F) at ABC1K7 may simultaneously affect protein stability and color-related metabolic pathways, making this locus a candidate gene for both variety differentiation and pericarp color regulation. Similar trait-marker colocalization has been reported in oil palm, where the VIRESCENS locus controls fruit color and directly affects oil quality traits (Singh et al., 2014). Our findings extend this paradigm to coconut, suggesting that variety-differentiating SNPs may inherently capture domestication- or breeding-selected trait loci.

(2) **Selective hitchhiking.** Divergent breeding for pericarp color may have driven allele frequency divergence in surrounding genomic regions, generating concordant differentiation patterns in non-functional SNPs near the selected loci. Similar patterns of marker-trait colocalization under breeding selection have been documented in perennial industrial crops, where GWAS-identified loci overlap with variety-discriminating genomic intervals (Cheng et al., 2023; Bazakos et al., 2023).

(3) **Marker density artifact.** The panel SNP density within the CDI-panel (2.8 SNPs/Mb) is a product of panel ascertainment and increases the probability of coincidental overlap with GWAS signals; an earlier claim that this density is seven times the genome-wide average was based on a mistaken denominator (the Chr16 interval density) and is withdrawn (correction, 2026-12-13). Other Chr5 regions (e.g., Cluster B at 0.2 SNPs/Mb) show lower panel SNP density, but density comparisons among ascertained panel SNPs cannot by themselves establish or exclude a biological concentration.

Distinguishing among these mechanisms would require population genetic statistics and functional validation—analyses that represent next steps beyond the current observational evidence.

### 3.3 Limitations and future directions

Several limitations should be acknowledged. First, the panel was developed and validated exclusively within the W5–W6 germplasm. Its intended use is W5/W6 mutual authentication—distinguishing these two closely related commercial varieties in industrial supply chains—and it has not been tested as a universal coconut variety identification tool. Cross-validation against other Wenye series cultivars (2/3/4), local tall types, and wild germplasm is essential before any broader deployment. Until such validation is performed, we recommend that the panel be used strictly for W5–W6 discrimination, with samples of unknown identity requiring independent verification. Second, pericarp color prediction is inferred from GWAS colocalization, and functional roles of ABC1K7 and HAP8 remain at the candidate level pending independent validation. The GWAS sample size (n = 135) is modest for fine mapping of complex industrial traits, and the colocalization evidence, while persuasive, is observational—distinguishing among pleiotropy, hitchhiking, and density effects will require additional population genetic and functional data. Finally, the validation set imbalance (10 W5 vs. 67 W6) reflects the natural distribution of these varieties in the sampled population; we addressed this through balanced accuracy and Wilson confidence interval reporting to ensure reliable performance interpretation. Two accounting issues also remain open (noted 2026-12-13): the accounted sample subsets (213 training + 12 formal validation + 65 PCA-outlier = 290) do not sum to the 310 sampled individuals, and the disposition of the remaining 20 samples is undocumented; and 12 of the 77 validation samples were reused from the first validation round, so fully independent external validation is still outstanding.

Despite these limitations, the panel in its current form is immediately useful for the coconut industrial supply chain. Complete marker information and primer sequences (Table S2), standardized analysis protocols (Supplementary Materials and Methods), and a Naive Bayes classifier R script (Supplementary Software S1) are intended to facilitate independent adoption and further validation. [Correction, 2026-12-13: these supplementary items are not present in this repository, which contains only the manuscript and figure files; they remain to be deposited.]

---

## 4. Materials and methods

### 4.1 Plant materials and phenotyping

Leaf samples from 310 W5 and W6 trees were collected at the Coconut Research Institute, CATAS (Wenchang, Hainan, 19.6°N, 110.8°E). Young spear leaves were flash-frozen in liquid nitrogen and stored at −80°C. Fruit pericarp color was measured at the equatorial region using a CR-400 colorimeter (Konica Minolta, Japan), recording CIE-Lab parameters (L*, a*, b*). After quality control and PCA-based outlier exclusion, 213 samples (78 W5 + 135 W6) were retained for model construction, 12 (6 W5 + 6 W6) for formal validation, with 65 PCA-outlier samples included in a secondary validation round (together with the reused 12 formal validation samples; see Results). A subset of 135 samples with complete phenotypic data was used for GWAS. [Accounting note, 2026-12-13: 213 + 12 + 65 = 290, not 310; the disposition of the remaining 20 sampled individuals is not documented in the current records and must be reconciled before the sample counts are cited. The sample-level QC criterion previously stated here ("removing samples with missing rate > 90%") also conflicts with the SNP-level missing-rate filter (< 20%) stated below; which criterion was actually applied needs to be confirmed from the analysis records.]

### 4.2 DNA extraction and whole-genome resequencing

Genomic DNA was extracted using the Tiangen Plant Genomic DNA Kit (TIANGEN, Beijing). Libraries (insert size ~350 bp) were sequenced on the DNBSEQ-T7 platform (MGI, China) with paired-end 150 bp reads at ≥24 Gb per sample. Clean reads were aligned to the coconut reference genome (Xiao et al., 2017) [Reference-genome assembly accession and annotation version are not recorded in this manuscript and remain to be supplied; coordinates and gene IDs are valid only within the reference version actually used.] using BWA v0.7.17 (Li and Durbin, 2009). SAMtools v1.9 (Danecek et al., 2021) and GATK v4.2 were used for sorting, duplicate removal, and variant calling.

### 4.3 SNP selection and panel development

Following standard QC (quality > 30, missing rate < 20%, MAF > 0.05), genetic differentiation between W5 and CK was assessed using Weir and Cockerham's Fst computed per-SNP with VCFtools v0.1.16 (Danecek et al., 2011) across the CDI-panel region (Chr5:16.2–22.1 Mb). To ensure biologically interpretable Fst values, SNPs with Weir & Cockerham Fst estimates exceeding 1.0 (~32% of SNPs) were excluded from mean and percentile summaries, consistent with the theoretical expectation that Weir & Cockerham's estimator can produce values outside [0,1] for highly divergent populations (Bhatia et al., 2013). Candidate SNPs for panel construction required Fst > 0.8 and significant genotype frequency differences between varieties (χ² test, P < 0.001). After MassARRAY (Agena Bioscience, USA) pre-screening to remove unstable loci, 24 high-quality SNPs were retained. A Naive Bayes classifier was constructed using cumulative log-probability scoring. We selected Naive Bayes for its computational simplicity, probabilistic output for decision boundary visualization, and stability with the small feature set (24 SNPs). Alternative classifiers including Random Forest (Breiman, 2001) and logistic regression produced identical classification outcomes (all 100% accuracy; Supplementary Note S1). Detailed procedures are provided in Supplementary Materials and Methods.

### 4.4 GWAS

GWAS was conducted using GEMMA v0.94.1 (Zhou and Stephens, 2012) with a mixed linear model incorporating population structure (P + K). The first five principal components from PCA were included as fixed effects to account for population stratification. A kinship matrix (K) was included as a random effect to control for familial relatedness. A nominal significance threshold of −log₁₀P > 6.0 was applied. [Correction, 2026-12-13: this threshold was previously described as Bonferroni-corrected, but the number of SNPs actually tested was not reported; −log₁₀P > 6.0 corresponds to Bonferroni correction for ~10⁶ tests, whereas resequencing-scale test counts would require approximately −log₁₀P > 8.4. The threshold should be restated once the actual test count is known.] Candidate genes were annotated against the coconut reference genome (Xiao et al., 2017) and Arabidopsis homologs (TAIR10). GWAS model fit was validated by QQ-plot inspection (genomic inflation factor λ = 1.02).

### 4.5 Statistical analysis

Between-variety comparisons used two-tailed Student's t-test. Marker discrimination power was compared using Mann-Whitney U test. The binomial calculation for Chr5 SNP concentration assumed independent, uniform distribution of SNPs across 16 chromosomes; because panel SNPs were actively selected for differentiation and CDI-panel SNPs are linked, this assumption does not hold and the resulting P value is not used as evidence of non-random concentration (correction, 2026-12-13). Model performance was assessed using balanced accuracy—the arithmetic mean of per-class recall—to account for the imbalanced validation set (10 W5 vs. 67 W6). The 95% confidence interval for accuracy was computed using the Wilson score method (Wilson, 1927). Leave-one-out cross-validation (LOOCV) was performed on the 213-sample training set. All analyses were performed in R v4.2.

---

## 5. Conclusion

We validated a 24-SNP panel that distinguishes W5 and W6 coconut varieties with balanced accuracy of 1.00 (95% Wilson CI: 95.3–100%). Nineteen of the 24 panel SNPs are located on Chr5, 17 of them within a ~6 Mb interval (CDI-panel) overlapping pericarp color GWAS signals; whether this distribution reflects divergent breeding for fruit color, panel ascertainment, or both cannot be decided from the panel composition alone. The panel provides a potentially cost-effective tool (USD 3–5/sample) for industrial authentication, pending fully independent external validation.

---

## CRediT authorship contribution statement

**Chengxu Sun:** Conceptualization, Methodology, Formal analysis, Writing – original draft, Supervision, Funding acquisition. **Hongxing Cao:** Conceptualization, Resources, Supervision, Project administration, Funding acquisition. **Qi Wang:** Investigation, Data curation, Software, Validation. **Ninghuan You:** Investigation, Visualization. **Jun Zhang:** Resources. **Haitang Qin:** Resources. **Haikuo Fan:** Resources.

## Declaration of competing interest

The authors declare that they have no known competing financial interests or personal relationships that could have appeared to influence the work reported in this paper.

## Data availability

**Correction note (2026-12-13):** earlier versions of this manuscript stated that the whole-genome resequencing data were deposited in the NCBI Sequence Read Archive under BioProject PRJNA1477953, that the 24-SNP panel genotyping data, analysis scripts, and supplementary materials are available at https://palm.suncx.top/papers/ICP/, and that source data for all figures and tables are provided with this paper. Verified on 2026-12-13 via the submitter's NCBI Submission Portal account: BioProject PRJNA1477953 ("Transcriptomic profiling of coconut endosperm development across three cultivars reveals decanalization of flavonoid pathway during dwarf cultivar domestication") is the authors' RNA-seq dataset — 27 samples (W5/W6/CK × TP1/TP2/TP3 × three biological replicates; NovaSeq 6000, paired-end 150 bp, ~6 Gb per sample; BioSample SAMN60825199–SAMN60825225; SRA runs SRR39650742–SRR39650768) — currently under embargo (status: to be released) with a scheduled public release date of 2027-12-31, so its absence from public NCBI search until that date is expected. PRJNA1477953 is therefore an RNA-seq accession, not a whole-genome resequencing accession; the earlier statement was incorrect and is withdrawn. The accession for the whole-genome resequencing data used in this study remains to be supplied and must not be cited under PRJNA1477953. Checked on 2026-12-13, palm.suncx.top is reachable but currently hosts only the THESEUS tool and the 17-species PPR census, and does not host this study's genotyping data, analysis scripts, or supplementary materials; this statement will be updated once those materials are deposited. This repository contains only the manuscript and figure files: it contains no genotyping data, analysis scripts, supplementary tables/software, or figure/table source data, which remain to be deposited.

## Funding

This work was supported by the International Science and Technology Cooperation Research and Development Project of Hainan Provincial Department of Science and Technology (GHYF2025027), the Key Research and Development Project of Hainan Provincial Department of Science and Technology (ZDYF2026XDNY143), and the Central Finance Forestry Science and Technology Promotion Demonstration Fund Project of Hainan Province (琼〔2024〕TG07号).

---

## References

[1] Bazakos C, Alexiou K G, Ramos-Onsins S, et al. Whole genome scanning of a Mediterranean basin hotspot collection provides new insights into olive tree biodiversity and biology. The Plant Journal, 2023, 116: 1204–1220. https://doi.org/10.1111/tpj.16270

[2] Bhatia G, Patterson N, Sankararaman S, Price A L. Estimating and interpreting FST: the impact of rare variants. Genome Research, 2013, 23: 1514–1521. https://doi.org/10.1101/gr.154831.113

[3] Chan K X, et al. Sensing and signaling of oxidative stress in chloroplasts by inactivation of the SAL1 phosphoadenosine phosphatase. Proceedings of the National Academy of Sciences, 2016, 113: E4567–E4576. https://doi.org/10.1073/pnas.1604936113

[4] Cheng H, Song X, Hu Y, et al. Chromosome-level wild Hevea brasiliensis genome provides new tools for genomic-assisted breeding and valuable loci to elevate rubber yield. Plant Biotechnology Journal, 2023, 21: 1558–1572. https://doi.org/10.1111/pbi.14018

[5] Collard B C Y, Mackill D J. Marker-assisted selection: an approach for precision plant breeding in the twenty-first century. Philosophical Transactions of the Royal Society B, 2008, 363: 557–572. https://doi.org/10.1098/rstb.2007.2170

[6] Danecek P, Auton A, Abecasis G, et al. The variant call format and VCFtools. Bioinformatics, 2011, 27: 2156–2158. https://doi.org/10.1093/bioinformatics/btr330

[7] Danecek P, Bonfield J K, Liddle J, et al. Twelve years of SAMtools and BCFtools. GigaScience, 2021, 10: giab008. https://doi.org/10.1093/gigascience/giab008

[8] Foale M. The coconut odyssey. ACIAR Monograph, 2003, 101: 1–132.

[9] Gordon M H, Rahman I A. Effect of processing on the composition and oxidative stability of coconut oil. Journal of the American Oil Chemists' Society, 1991, 68: 574–576. https://doi.org/10.1007/bf02660153

[10] He S, Wang L, et al. Rapid authentication of endangered Cistanche Herba (Rou Cong Rong) using a high-throughput multi-SNP panel and MALDI-TOF MS platform. Frontiers in Plant Science, 2025, 16: 1677826. https://doi.org/10.3389/fpls.2025.1677826

[11] Li H, Durbin R. Fast and accurate short read alignment with Burrows-Wheeler transform. Bioinformatics, 2009, 25: 1754–1760. https://doi.org/10.1093/bioinformatics/btp324

[12] Lundquist P K, Davis J I, van Wijk K J. ABC1K atypical kinases in plants: filling the organellar kinase void. Trends in Plant Science, 2012, 17: 546–555. https://doi.org/10.1016/j.tplants.2012.05.010

[13] Pati R, Chauhan R, Singh A, et al. Development of genome-wide SNP markers for genetic diversity and population structure analysis in coconut. Tree Genetics & Genomes, 2021, 17: 38. https://doi.org/10.1007/s11295-021-01515-0

[14] Perera P I P, et al. Coconut genetic resources: diversity, characterization and utilization. In: Coconut Biotechnology: Botany, Breeding and Genetic Resources. Springer, 2020: 65–95. https://doi.org/10.1007/978-3-030-44988-4_4

[15] Semagn K, Babu R, Hearne S, Olsen M. Single nucleotide polymorphism genotyping using Kompetitive Allele Specific PCR (KASP): overview of the technology and its application in crop improvement. Molecular Breeding, 2014, 33: 1–14. https://doi.org/10.1007/s11032-013-9917-x

[16] Singh R, et al. The oil palm VIRESCENS gene controls fruit colour and encodes a R2R3-MYB. Nature Communications, 2014, 5: 4106. https://doi.org/10.1038/ncomms5106

[17] Wilson E B. Probable inference, the law of succession, and statistical inference. Journal of the American Statistical Association, 1927, 22: 209–212. https://doi.org/10.1080/01621459.1927.10502953

[18] Xiao Y, Xu P, Fan H, et al. The genome draft of coconut (Cocos nucifera). GigaScience, 2017, 6: 1–11. https://doi.org/10.1093/gigascience/gix095

[19] Zhao Y, Huang J, Jei V, et al. Development of KASP markers for DNA fingerprinting in fiber-type hemp germplasms. Industrial Crops and Products, 2025, 237: 122320. https://doi.org/10.1016/j.indcrop.2025.122320

[20] Zhou X, Stephens M. Genome-wide efficient mixed-model analysis for association studies. Nature Genetics, 2012, 44: 821–824. https://doi.org/10.1038/ng.2310

[21] Breiman L. Random forests. Machine Learning, 2001, 45: 5–32. https://doi.org/10.1023/A:1010933404321

[22] Seyum E G, Bille N H, Abtew W G, et al. Genomic selection in tropical perennial crops and plantation trees: a review. Molecular Breeding, 2022, 42: 58. https://doi.org/10.1007/s11032-022-01326-4

[23] Perera L, Russell J R, Provan J, et al. Use of microsatellite DNA markers to investigate the level of genetic diversity and population genetic structure of coconut (Cocos nucifera L.). Genome, 2000, 43: 15–21. https://doi.org/10.1139/g99-079

[24] Miller A J, Gross B L. From forest to field: Perennial fruit crop domestication. American Journal of Botany, 2011, 98: 1389–1414. https://doi.org/10.3732/ajb.1000522

[25] Sathishkumar R, Mohanrao M D, Geethanjali S, et al. A simple and cost-effective SNP genotyping assay for marker-assisted selection of wilt resistance in castor breeding. Industrial Crops and Products, 2025, 225: 120693. https://doi.org/10.1016/j.indcrop.2025.120693

[26] Pattemore J A, Rice N, Marshall D F, et al. Cereal variety identification using MALDI-TOF mass spectrometry SNP genotyping. Journal of Cereal Science, 2010, 52: 356–361. https://doi.org/10.1016/j.jcs.2010.06.004

[27] Torkamaneh D, Belzile F. Scanning and filling: ultra-dense SNP genotyping combining genotyping-by-sequencing, SNP array and whole-genome resequencing data. PLOS ONE, 2015, 10: e0131533. https://doi.org/10.1371/journal.pone.0131533

[28] Mauro-Herrera M, Meerow A W, Borrone J W, et al. Usefulness of WRKY gene-derived markers for assessing genetic population structure: An example with coconut (Cocos nucifera L.). Scientia Horticulturae, 2007, 115: 19–26. https://doi.org/10.1016/j.scienta.2007.07.005

[29] Purcell S, Neale B, Todd-Brown K, et al. PLINK: a tool set for whole-genome association and population-based linkage analyses. American Journal of Human Genetics, 2007, 81: 559–575. https://doi.org/10.1086/519795

[30] McKenna A, Hanna M, Banks E, et al. The Genome Analysis Toolkit: a MapReduce framework for analyzing next-generation DNA sequencing data. Genome Research, 2010, 20: 1297–1303. https://doi.org/10.1101/gr.107524.110

---

## Tables

### Table 1. Major GWAS signals colocalized with the Chr5 CDI-panel

| Peak | Chr | Position (bp) | Trait | −log₁₀P | Gene | Arabidopsis homolog | Annotation |
|:----:|:---:|:------------:|:----:|:-------:|:----|:------------------|:-----------|
| 1 | Chr5 | 20,259,172 | PC_a | 39.66 | AZ05G0104330 | AT3G07700 | ABC1K7 plastid kinase |
| 2 | Chr5 | 20,259,172 | PC_L | 8.27 | AZ05G0104330 | AT3G07700 | ABC1K7 (same locus, candidate pleiotropic) |
| 3 | Chr5 | 21,942,533 | PC_b | 10.58 | AZ05G0105080 | AT5G56250 | HAP8 GPI-anchored protein |
| 4 | Chr5 | 8,442,215 | PC_a | 10.18 | AZ05G0029250 | AT1G08070 | OTP82 chloroplast RNA editing |
| 5 | Chr5 | 6,590,448 | PC_a | 9.49 | AZ05G0022560 | AT3G16640 | TCTP1 TOR pathway |
| 6 | Chr4 | 22,198,316 | PC_a | 10.18 | AZ04G0066530 | AT4G12770 | AUXILIN-LIKE2 |

### Table 2. Pericarp color trait statistics (n = 135)

| Trait | Mean ± SD | Range | CV (%) | W5 vs W6 direction | Significance |
|:------|:--------:|:-----:|:------:|:-----------------:|:-----------:|
| PC_a (redness) | 10.65 ± 6.25 | −7.72 ~ 20.10 | 58.67 | W5 > W6 | P < 0.01 |
| PC_b (yellowness) | 29.65 ± 3.27 | 20.90 ~ 36.99 | 11.04 | W6 > W5 | P < 0.01 |
| PC_L (lightness) | 47.10 ± 3.40 | 41.44 ~ 56.91 | 7.22 | W6 > W5 | P < 0.01 |

### Table 3. 24-SNP panel: chromosomal distribution and CDI-panel summary

| Region | Chromosome | No. of SNPs | Physical range (bp) | SNP density |
|:------|:---------:|:----------:|:------------------:|:----------:|
| Cluster A (CDI-panel) | Chr5 | 17 | 16,193,742 – 22,084,103 | 2.8 SNPs/Mb |
| Cluster B | Chr5 | 2 | 45,542,801 – 55,613,502 | 0.2 SNPs/Mb |
| Chr16 interval | Chr16 | 5 | 42,949,348 – 55,063,175 | 0.4 SNPs/Mb |
| **Total** | **2** | **24** | **—** | **—** |

---

## Figure captions

**Fig. 1.** Chromosomal distribution of the 24-SNP panel and GWAS colocalization on Chr5. (A) Physical map of Chr5 (60 Mb). (B) Physical distribution of 24 panel SNPs: Cluster A (16.2–22.1 Mb, 17 SNPs) and Cluster B (45.5–55.6 Mb, 2 SNPs). (C) GWAS signals on Chr5: red = PC_a, blue = PC_b, green = PC_L. ABC1K7 and HAP8 are highlighted. (D) Candidate gene positions on Chr5 (TCTP1, OTP82, ABC1K7, HAP8). (E) Core differentiation interval (CDI-panel, Chr5:16.2–22.1 Mb, yellow highlight) encompassing 17 panel SNPs, ABC1K7, and HAP8.

**Fig. 2.** Validation performance of the 24-SNP panel. (A) Naive Bayes log-probability scores for 77 validation samples (12 reused from the first validation round + 65 PCA-outlier samples; not a fully independent blind test). W5 samples (red circles) and W6 samples (blue circles) are completely separated; horizontal dashed line indicates decision boundary. (B) Confusion matrix. (C) ROC curve (AUC = 1.00).

**Fig. 3.** CDI-panel region characterization. (A) SNP density distribution along Chr5 (1 Mb sliding window); CDI-panel region highlighted in yellow. [Correction, 2026-12-13: the earlier "seven-fold enrichment over genome-wide average" description was based on a mistaken denominator and is withdrawn.] (B) GWAS −log₁₀P values for PC_a across the CDI-panel region. (C) Enlarged view of the CDI-panel showing spatial overlap of 17 panel SNPs (blue vertical lines), ABC1K7 (red arrow), and HAP8 (blue arrow).

---

## Supplementary materials

- Table S1: Complete genotyping data of 24 SNPs across 77 validation samples (12 reused + 65 PCA-outlier) with Naive Bayes probabilities
- Table S2: 24-SNP locus information (chromosome position, allele, flanking sequence, primer sequence, MAF, missing rate)
- Fig. S1: Population structure of the 135 resequenced coconut genomes (PCA + admixture)
- Supplementary Software S1: Naive Bayes classifier R script
- Supplementary Note S1: Alternative classifier comparison (Random Forest, logistic regression)
- Supplementary Materials and Methods: Detailed analysis workflow
