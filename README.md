# osdr-muscle-signature-replication

A fixed-signature, design-aware secondary analysis of a spaceflight-associated skeletal-muscle transcriptomic signature in mice, tested across independent NASA Open Science Data Repository (OSDR) missions, a hindlimb-unloading (HLU) analogue and a human skeletal-muscle tissue-chip payload.

Manuscript title: *Limited cross-mission reproducibility and muscle-dependent heterogeneity of a spaceflight-associated skeletal-muscle transcriptomic signature in mice* (in preparation).

Authors: Labony Sur, Souvik Sen, Aupurba Sarker.

---

## Contents

1. [What this repository is, and is not](#1-what-this-repository-is-and-is-not)
2. [Summary of findings](#2-summary-of-findings)
3. [Figures](#3-figures)
4. [Datasets and sources](#4-datasets-and-sources)
5. [Study design and methods](#5-study-design-and-methods)
6. [Repository structure](#6-repository-structure)
7. [Reproducing the analysis](#7-reproducing-the-analysis)
8. [Verification and reproducibility record](#8-verification-and-reproducibility-record)
9. [Limitations](#9-limitations)
10. [Supplementary data mapping](#10-supplementary-data-mapping)
11. [External resources and software](#11-external-resources-and-software)
12. [Citation, license and disclaimer](#12-citation-license-and-disclaimer)

---

## 1. What this repository is, and is not

**What it is.** A transparent, retrospective secondary analysis. A 145-gene skeletal-muscle signature (S1) was derived from Rodent Research-1 (RR-1) gastrocnemius and soleus, fixed in code, and then scored in independent cohorts. Every outcome is reported, including null and reversed results.

**What it is not.**
- It is not a new gene list proposed for biological interpretation.
- It does not show muscle atrophy, functional decline, longevity, astronaut clinical risk or therapeutic efficacy. All inputs are processed bulk RNA-seq tables, so results are transcriptomic associations only.
- It is not preregistered. No external preregistration exists. The signature definitions and hypothesis families were fixed in the analysis code, but the code was developed iteratively and the order in which analyses were conceived cannot be verified independently.
- It is not a systematic census of OSDR. The 12 studies were selected by the authors.
- No FASTQ reprocessing, read alignment or DESeq2 refitting was performed. GeneLab processing choices are inherited directly.

---

## 2. Summary of findings

All numbers below come from `results/tables/` (run `20261215T113204Z_cd3e23`). Effect sizes are Hedges' g (case minus control) with 95% noncentral-t confidence intervals. P values are two-sided exact permutation P values. BH denotes Benjamini-Hochberg adjustment within a predefined hypothesis family.

### Headline results

| Question | Result |
|---|---|
| Does S1 separate flight from ground in RR-4 quadriceps (primary endpoint, F1)? | Yes, in a very small cohort. 4 vs 4 mice, g = 2.39 (95% CI 0.56 to 4.13), AUC = 1.000 (Newcombe 95% CI 0.582 to 1.000), exact P = 0.0286. This equals the smallest P attainable in a 4 vs 4 design (2/70). |
| Does this survive removal of core clock genes? | Yes in RR-4. S1_noclock: g = 2.42, P = 0.0286. The 8 clock genes contribute 11.5% of the RR-4 score difference from 5.6% of the scored genes. |
| Does S1 replicate in RR-23 soleus? | No. g = 0.01, P = 0.981. |
| Does S1 replicate in RR-23 quadriceps? | No. The direction is reversed but not significant: g = -0.60, P = 0.205. |
| Does the four-muscle signature S2 replicate in RR-23? | Opposite directions in the two muscles. Soleus elevated (g = 1.36, BH P = 0.025), quadriceps reduced (g = -1.32, BH P = 0.021). S3 is reduced in quadriceps (g = -1.69, BH P = 0.011). |
| Is RR-23 interpretable as a clean spaceflight effect? | No. In RR-23, group is perfectly confounded with dissection date and post-flight live-return reloading (flight 2021-01-14, habitat ground control 2021-01-17, vivarium ground control 2021-01-20). |
| Hindlimb unloading (2 vs 4 mice)? | All signatures score lower in unloaded mice (AUC = 0.000), but P < 0.05 is mathematically unattainable (minimum two-sided P = 1/15 = 0.0667). |
| Human tissue-chip orthologs (OSD-684)? | Near-chance directional agreement: 46.8% (21 to 40 y) and 48.4% (65 to 80 y) of 126 tested one-to-one orthologs. |
| Pathway enrichment of S1? | No term survives BH in KEGG, WikiPathways or GO Biological Process. One Reactome term (BMAL1:CLOCK,NPAS2 Activates Circadian Gene Expression, R-HSA-1368108) passes within-library BH (P_BH = 0.0095) but not global BH (adjusted P = 0.107). |
| STRING network of S1? | 133 proteins, 76 edges versus 33 expected (PPI enrichment P = 7.54e-11). This reflects database prior knowledge and ascertainment, not experimental validation. |

### Interpretation in one paragraph

The single positive test is a small, previously published cohort (RR-4) and sits at the floor of its discrete permutation distribution. S1 does not generalise to RR-23, but RR-23 differs from RR-1 and RR-4 in collection design (live return, dissection about one day after return) and is fully confounded with dissection date, so the failure cannot be attributed to biology, mission heterogeneity or design alone. The honest conclusion is that cross-mission transcriptomic generalisability of this signature is limited and context-dependent, and that current OSDR data cannot cleanly test it. It is not that the RR-1 genes are biologically irrelevant.

### All 16 unit-level validation tests

Family F1 = primary endpoint, F2 = secondary spaceflight tests (BH within F2, 8 tests), F3 = hindlimb-unloading analogue (BH within F3, 3 tests), SENS = circadian sensitivity (descriptive, uncorrected). The dagger marks RR-23 cohorts in which group assignment is perfectly confounded with dissection day. C/Ctrl = case/control units.

| Family | Signature | Cohort (C/Ctrl) | Genes scored | g [95% CI] | AUC | P | P_BH | Sign of mean difference |
|---|---|---|---|---|---|---|---|---|
| F1 | S1 | RR-4 quadriceps (4/4) | 144 | +2.39 [0.56, 4.13] | 1.000 | 0.0286 | n/a | positive |
| F2 | S2 | RR-4 quadriceps (4/4) | 496 | +1.21 [-0.21, 2.55] | 0.875 | 0.1143 | 0.2286 | positive |
| F2 | S3 | RR-4 quadriceps (4/4) | 288 | +1.01 [-0.35, 2.30] | 0.875 | 0.1429 | 0.2286 | positive |
| F2 | S1 | RR-23 soleus, dagger (9/9) | 145 | +0.01 [-0.87, 0.89] | 0.432 | 0.9810 | 0.9810 | about zero |
| F2 | S2 | RR-23 soleus, dagger (9/9) | 510 | +1.36 [0.34, 2.33] | 0.840 | 0.0095 | 0.0253 | positive |
| F2 | S3 | RR-23 soleus, dagger (9/9) | 288 | +0.24 [-0.65, 1.12] | 0.580 | 0.5921 | 0.6767 | positive |
| F2 | S1 | RR-23 quadriceps, dagger (9/9) | 145 | -0.60 [-1.49, 0.31] | 0.395 | 0.2051 | 0.2735 | negative |
| F2 | S2 | RR-23 quadriceps, dagger (9/9) | 510 | -1.32 [-2.29, -0.31] | 0.136 | 0.0052 | 0.0209 | negative |
| F2 | S3 | RR-23 quadriceps, dagger (9/9) | 288 | -1.69 [-2.72, -0.61] | 0.074 | 0.0014 | 0.0112 | negative |
| F3 | S1 | HLU gastrocnemius (2/4) | 144 | -4.42 [-7.63, -1.17] | 0.000 | 0.0667 | 0.0667 | negative |
| F3 | S2 | HLU gastrocnemius (2/4) | 486 | -2.23 [-4.20, -0.17] | 0.000 | 0.0667 | 0.0667 | negative |
| F3 | S3 | HLU gastrocnemius (2/4) | 288 | -3.74 [-6.55, -0.88] | 0.000 | 0.0667 | 0.0667 | negative |
| SENS | S1_noclock | RR-4 quadriceps (4/4) | 136 | +2.42 [0.58, 4.17] | 1.000 | 0.0286 | n/a | positive |
| SENS | S1_noclock | RR-23 soleus, dagger (9/9) | 137 | -0.33 [-1.21, 0.56] | 0.370 | 0.4748 | n/a | negative |
| SENS | S1_noclock | RR-23 quadriceps, dagger (9/9) | 137 | -0.91 [-1.83, 0.03] | 0.346 | 0.0575 | n/a | negative |
| SENS | S1_noclock | HLU gastrocnemius (2/4) | 136 | -4.79 [-8.23, -1.32] | 0.000 | 0.0667 | n/a | negative |

Note on labels: the column `direction_vs_signature` in `results/tables/sample_level_validation.csv` is assigned from the sign of the mean score difference only. For RR-23 soleus S1 it reads "concordant" although the difference is +0.002 and AUC is 0.432. Treat that cell as null.

### Other findings

- **Signature sizes.** S1 = 145 genes (93 up, 52 down; 8 clock or clock-output genes; 6 without symbols) from 14,570 genes tested in both RR-1 gastrocnemius and soleus. S2 = 510 genes (300 up, 210 down). S3 = 288 genes (141 up, 147 down, 0 clock genes). S1_noclock = 137 genes (90 up, 47 down).
- **Threshold sensitivity.** S1 size depends strongly on thresholds. At FDR < 0.05 it is 145 genes, 61 with |log2FC| >= 0.5 and 15 with >= 1.0. At FDR < 0.01 it is 77, 44 and 11 genes. At FDR < 0.10 it is 232, 79 and 17 genes.
- **Three RR-23 groups.** Habitat and vivarium ground controls are both on Earth, yet they differ strongly for S1 (habitat minus vivarium: soleus g = -1.72, quadriceps g = -1.34). In quadriceps, scores fall monotonically with dissection date for S1, S2 and S3 (vivarium > habitat > flight). Housing hardware, dissection day or both therefore produce effects comparable to or larger than the flight contrast. For S2 in soleus the habitat-versus-vivarium effect (g = -0.84) is smaller than the flight-versus-habitat effect (g = +1.60). P values are not computed for these comparisons because each group was dissected on a different date.
- **Circadian signal across tissues.** The descriptive circadian antiphase index (positive arm Bmal1, Clock, Npas2 minus negative arm and outputs Per1 to Per3, Dbp, Nr1d1, Nr1d2, Tef, Hlf, Ciart) is positive in every murine spaceflight cohort, including skin and liver (range +1.05 to +3.03), and negative or near zero in HLU (-0.345) and human myobundles (+0.017 and -0.876). Because euthanasia time of day is not recorded in these datasets, a true systemic clock perturbation cannot be distinguished from a sampling-phase offset between flight and ground harvests.
- **Gene-level directional agreement** (descriptive, Wilson 95% CI). S1 agrees with RR-4 in 72.2% of genes (expected by sign balance 49.2%). Agreement is near chance in RR-23 soleus (49.0%) and below 44% in RR-23 quadriceps (43.5%) and HLU (41.0%).
- **Sample QC.** Two RR-23 soleus flight samples (`RR23_R-SLS_FLT_F3`, robust z = -8.8; `RR23_R-SLS_FLT_F9`, robust z = -4.6) have low inter-sample correlation. They were retained and flagged, not removed, to avoid post hoc exclusion.

---

## 3. Figures

All figures are in `results/figures/` as PNG and PDF. Figure numbering below follows the manuscript.

**Figure 1. RR-1 discovery volcano plots** (`Fig1_RR1_discovery_volcano`). Gastrocnemius (OSD-101) and soleus (OSD-104); S1 genes highlighted; both panels use the same 12 mice.

![Figure 1](results/figures/Fig1_RR1_discovery_volcano.png)

**Figure 2. Within-animal discovery concordance of S1** (`Fig2_S1_discovery_concordance`). Gastrocnemius against soleus log2 fold change for 14,570 genes. This reflects within-animal consistency, not independent replication.

![Figure 2](results/figures/Fig2_S1_discovery_concordance.png)

**Figure 3. Sample-level scores in RR-4 quadriceps** (`Fig3_RR4_sample_scores`). S1, S1_noclock, S2 and S3, n = 4 vs 4, with exact permutation P, Hedges' g and AUC.

![Figure 3](results/figures/Fig3_RR4_sample_scores.png)

**Figure 4. Forest plot of all 16 validation tests** (`Fig7_validation_forest_plot`). Hedges' g with 95% CI by hypothesis family; dagger marks RR-23 cohorts confounded with dissection day. The file name keeps the order of the analysis code, not the manuscript figure number.

![Figure 4](results/figures/Fig7_validation_forest_plot.png)

**Figure 5. RR-23 three-group descriptive scores** (`Fig4_RR23_three_group_scores`). Flight, habitat ground control and vivarium ground control, with dissection dates; no P values because group equals dissection date.

![Figure 5](results/figures/Fig4_RR23_three_group_scores.png)

**Figure 6. Core clock-gene log2 fold change across all 13 contrasts** (`Fig5_clock_gene_log2fc`). Symmetric uncapped colour scale; dots mark adjusted P < 0.05.

![Figure 6](results/figures/Fig5_clock_gene_log2fc.png)

**Figure 7. Exploratory pathway over-representation of S1** (`Fig6_exploratory_pathway_enrichment`). Top terms across KEGG, WikiPathways, GO Biological Process and Reactome. Only the Reactome circadian term passes within-library BH.

![Figure 7](results/figures/Fig6_exploratory_pathway_enrichment.png)

**Supplementary figures** (not in the main manuscript, archived here).

- `Fig8_circadian_antiphase_and_decomposition`: circadian antiphase index and additive decomposition of the S1 score difference into clock and non-clock genes.
- `Fig9_cross_cohort_direction_agreement`: cross-cohort gene-level directional agreement.

---

## 4. Datasets and sources

All inputs are public, processed NASA OSDR / GeneLab products: DESeq2 differential-expression tables, normalised count matrices, sample tables and ISA-Tab metadata archives. The pipeline downloads 40 files (982,538,905 bytes, about 937 MiB) from the OSDR data-manager API. The exact download URL, file size, manifest date and SHA-256 checksum of every file are in `results/provenance/input_files.csv` (also `supplementary/SD6_input_file_manifest.csv`).

Study pages follow the pattern `https://osdr.nasa.gov/bio/repo/data/studies/OSD-<number>`. The download URLs in the manifest follow the pattern `https://osdr.nasa.gov/geode-py/ws/studies/OSD-<number>/download?source=datamanager&file=<file name>` and were all fetched successfully in the verification run.

| Accession | Mission or model | Tissue | Role in this analysis | Units (case/control) | Study page |
|---|---|---|---|---|---|
| OSD-101 | RR-1 | Left gastrocnemius | Discovery (S1, S2) | 6/6 | [OSD-101](https://osdr.nasa.gov/bio/repo/data/studies/OSD-101) |
| OSD-104 | RR-1 | Soleus (bilateral) | Discovery (S1, S2) | 6/6 | [OSD-104](https://osdr.nasa.gov/bio/repo/data/studies/OSD-104) |
| OSD-103 | RR-1 | Left quadriceps | Same RR-1 animals (S2) | 6/6 | [OSD-103](https://osdr.nasa.gov/bio/repo/data/studies/OSD-103) |
| OSD-105 | RR-1 | Left tibialis anterior | Same RR-1 animals (S2) | 6/6 | [OSD-105](https://osdr.nasa.gov/bio/repo/data/studies/OSD-105) |
| OSD-326 | RR-4 | Quadriceps femoris | Primary endpoint (F1), secondary (F2) | 4/4 | [OSD-326](https://osdr.nasa.gov/bio/repo/data/studies/OSD-326) |
| OSD-770 | RR-23 | Right soleus | Secondary (F2); three-group audit | 9/9 (+9 vivarium) | [OSD-770](https://osdr.nasa.gov/bio/repo/data/studies/OSD-770) |
| OSD-666 | RR-23 | Right quadriceps | Secondary (F2); three-group audit | 9/9 (+9 vivarium) | [OSD-666](https://osdr.nasa.gov/bio/repo/data/studies/OSD-666) |
| OSD-876 | Hindlimb unloading | Gastrocnemius | Analogue (F3) | 2/4 | [OSD-876](https://osdr.nasa.gov/bio/repo/data/studies/OSD-876) |
| OSD-684 | CUBELAB tissue chip | Human myoblasts (21 to 40 y; 65 to 80 y) | Descriptive, in vitro | 3/3 per stratum | [OSD-684](https://osdr.nasa.gov/bio/repo/data/studies/OSD-684) |
| OSD-243 | RR-6 | Dorsal skin (about 60 d) | Non-muscle filter (S3), clock audit | 9/10 | [OSD-243](https://osdr.nasa.gov/bio/repo/data/studies/OSD-243) |
| OSD-245 | RR-6 | Liver (about 60 d) | Non-muscle filter (S3), clock audit | 10/10 | [OSD-245](https://osdr.nasa.gov/bio/repo/data/studies/OSD-245) |
| OSD-379 | RR-8 | Liver, left lobe (10 to 12 wk) | Non-muscle filter (S3), clock audit | 10/10 | [OSD-379](https://osdr.nasa.gov/bio/repo/data/studies/OSD-379) |

The study-page links use the standard OSDR address format; they were not opened while this README was prepared. The data-manager download links in the provenance manifest were exercised by the pipeline itself.

For each accession the pipeline verifies mission, organism and material type against the OSDR Biodata API (`results/tables/study_metadata_audit.csv`; all 12 studies verified) and extracts exactly one case-versus-control DESeq2 contrast with an automated orientation check (`group_label_orientation_check.csv`; no sign flips were needed).

### Mission and study metadata used

- **RR-1 (OSD-101, -103, -104, -105).** 16-week-old female C57BL/6J mice, 37 days in flight, carcasses preserved on orbit and dissected on the ground, ground controls on a 4-day delay. The four muscle cohorts share the same 12 animals (flight M23 to M28, ground control M33 to M38).
- **RR-4 (OSD-326).** Male C57BL/6J mice; 4 flight and 4 ground animals randomly selected for RNA-seq; ground study offset by 5 days; euthanasia 24 to 28 days after launch (Chakraborty et al. 2020, [doi:10.1002/jbmr.4102](https://doi.org/10.1002/jbmr.4102)). Collection timing within the contrast is not recorded in the audited metadata.
- **RR-23 (OSD-770, -666).** 16 to 17-week-old male C57BL/6J mice, 38 days in flight, live return on 2021-01-13. Flight, habitat ground control and vivarium ground control were dissected on 2021-01-14, 2021-01-17 and 2021-01-20. Both muscle cohorts share the same 18 flight and habitat-control animals.
- **HLU (OSD-876).** Gastrocnemius after 10 days of hindlimb unloading versus normally loaded controls (Correia et al., *Proc. Natl Acad. Sci. USA* 121, e2319724121, 2024; GEO accession [GSE237099](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE237099)). Sex, strain and age were not populated in the audited ISA-Tab summary fields and were not extracted. The reloaded group in this study was not used.
- **OSD-684.** Human skeletal-muscle tissue-chip autonomous payload flown on the International Space Station (Parafati et al., *npj Microgravity* 9, 77, 2023).

### Primary literature for the discovery and validation cohorts

- Chakraborty N. et al. Gene-metabolite network linked to inhibited bioenergetics in association with spaceflight-induced loss of male mouse quadriceps muscle. *J Bone Miner Res* 35, 2049 to 2057 (2020). [doi:10.1002/jbmr.4102](https://doi.org/10.1002/jbmr.4102)
- Polo S.H.L. et al. RNAseq analysis of rodent spaceflight experiments is confounded by sample collection techniques. *iScience* 23, 101733 (2020).
- Berrios D.C. et al. NASA GeneLab: interfaces for the exploration of space omics data. *Nucleic Acids Res* 49, D1515 to D1522 (2021).
- Gebre S.G. et al. NASA open science data repository: open science for life in space. *Nucleic Acids Res* 53, D1697 to D1710 (2025).
- Love M.I., Huber W., Anders S. Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. *Genome Biol* 15, 550 (2014). [doi:10.1186/s13059-014-0550-8](https://doi.org/10.1186/s13059-014-0550-8)

The full reference list is in the manuscript.

---

## 5. Study design and methods

### Frozen signatures

Built only from RR-1 data (and, for S3, RR-6 and RR-8 non-muscle filters). No validation cohort was used to build or tune any signature.

| Signature | Definition | Genes |
|---|---|---|
| S1 | Same non-zero log2FC direction and adjusted P < 0.05 in both RR-1 gastrocnemius and soleus | 145 |
| S2 | Same direction in all four RR-1 muscles and adjusted P < 0.05 in at least two | 510 |
| S3 | S2 genes fully tested in RR-6 skin, RR-6 liver and RR-8 liver, excluding 21 clock or clock-output genes and genes concordantly significant in at least two non-muscle contrasts | 288 |
| S1_noclock | S1 without its 8 clock genes | 137 |

S1 and S2 are derived within the same 12 animals, so their agreement is within-animal consistency, not independent replication. S3 is a filtering heuristic, not proof of muscle specificity.

### Scoring and inference

- Normalised counts are transformed as log2(count + 1). Each signature gene is z-scored across all samples of a contrast without using group labels, and genes with non-finite values or zero variance are dropped.
- The sample score is the signed mean z-score (up genes positive, down genes negative).
- Groups are compared by exact permutation enumeration over all label allocations preserving group sizes (70 for 4 vs 4, 48,620 for 9 vs 9, 15 for 2 vs 4), two-sided. The experimental unit is the individual mouse or donor, identified from ISA-Tab Source Name.
- Effect sizes: Hedges' g with noncentral-t confidence intervals (assumes normality and equal variance, descriptive with 2 to 9 units per group), AUC with Newcombe intervals, Hodges-Lehmann shift with exact Mann-Whitney intervals.
- Where group is perfectly confounded with dissection day (RR-23), no within-block permutation exists. The unrestricted test then addresses a composite condition package (spaceflight plus reloading plus dissection day), and attribution to spaceflight alone is not identifiable.

### Hypothesis families

| Family | Tests | Correction |
|---|---|---|
| F1 primary | S1 in RR-4 quadriceps | none (single test) |
| F2 secondary spaceflight | S2 and S3 in RR-4; S1, S2, S3 in RR-23 soleus and quadriceps (8 tests) | BH within family |
| F3 analogue | S1, S2, S3 in HLU gastrocnemius (3 tests) | BH within family |
| SENS circadian sensitivity | S1_noclock in RR-4, RR-23 soleus, RR-23 quadriceps, HLU (4 tests) | none, descriptive |
| Descriptive | RR-23 three-group effects, gene-level agreement, circadian antiphase index, human ortholog agreement, ORA, STRING | no validation P values |

### Cross-species mapping and enrichment

- Mouse to human mapping uses Ensembl release 116 one-to-one orthology (BioMart archive with a rate-limited REST fallback). 130 of 145 S1 genes map one-to-one (14 have no human ortholog, 1 has only non-one-to-one homology); 126 are tested in OSD-684. Mapping by upper-casing mouse symbols is retained only as a sensitivity check.
- Over-representation analysis is hypergeometric against the RR-1 tested background, with terms of 5 to 500 background genes, BH within list by library and global BH as a sensitivity analysis. Libraries: KEGG_2019_Mouse and WikiPathways_2019_Mouse (mouse symbols), GO_Biological_Process_2023 and Reactome_2022 (human orthologs). Library snapshots with checksums are in `results/provenance/enrichment_libraries/`.
- STRING v12.5, *Mus musculus* (taxon 10090), required score 400, tested genes as background.

---

## 6. Repository structure

```
osdr-muscle-signature-replication/
├── README.md
├── LICENSE                        MIT (code); CC BY 4.0 (results and supplementary)
├── CITATION.cff
├── requirements.txt               pinned versions from the verified run
├── .gitignore
├── notebooks/
│   └── osdr-muscle-signature-replication.ipynb   complete deterministic pipeline
├── results/                       unpacked output bundle of run 20261215T113204Z_cd3e23
│   ├── REPORT.md                  machine-generated scientific run report
│   ├── run_summary.json           versions, seed, hardware, configuration
│   ├── tables/                    45 CSV files (signatures, scores, statistics, audits, ORA, STRING)
│   ├── figures/                   Fig1 to Fig9 as PNG and PDF
│   └── provenance/
│       ├── input_files.csv        URL, size, SHA-256 and manifest date of all 40 inputs
│       ├── issues.csv             recorded warnings and limitations
│       ├── api_responses.csv, api_errors.csv, runtime_by_stage.csv
│       ├── string_ppi_enrichment_response.json
│       └── enrichment_libraries/  GMT snapshots of the four Enrichr libraries
└── supplementary/                 Supplementary Data 1 to 6 (see section 10)
```

The raw OSDR inputs (about 937 MiB) are not stored in the repository. The notebook downloads them and checks size and SHA-256 against the manifest.

Pipeline stages inside the notebook, in order: `metadata_verification`, `download`, `parse_and_qc`, `design_audit`, `signature_construction`, `statistical_unit_tests`, `sample_scoring_and_inference`, `descriptive_analyses`, `orthology`, `enrichment`, `string`, `figures`, `gpu_benchmark`, `report`, `provenance`, `validation`, `zip`. Per-stage timings of the verified run are in `results/provenance/runtime_by_stage.csv`.

---

## 7. Reproducing the analysis

Requirements: Python 3.13 (the verified run used 3.13.16), internet access to `osdr.nasa.gov`, `maayanlab.cloud`, `string-db.org` and `ensembl.org`, and about 1 GiB of free disk space for downloads. A GPU is not needed: all 24 signature scorings and all 16 exact permutation tests ran on CPU, and GPU code is only used for an optional benchmark.

### Option A: Kaggle or Colab

1. Upload `notebooks/osdr-muscle-signature-replication.ipynb`, enable internet, and run all cells from a fresh kernel (Restart and Run All).
2. On Kaggle the results archive is written to `/kaggle/working/osdr-muscle-signature-replication_RESULTS.zip`.

### Option B: local

```bash
git clone https://github.com/<user>/osdr-muscle-signature-replication.git
cd osdr-muscle-signature-replication
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd notebooks
jupyter nbconvert --to notebook --execute --inplace osdr-muscle-signature-replication.ipynb
```

Outside Kaggle the notebook writes to the current working directory (`astro_runs/<run id>/` and `osdr-muscle-signature-replication_RESULTS.zip`). Two environment variables are recognised: `ASTRO_WORK_DIR` (output location) and `ASTRO_CACHE_DIR` (download cache). These names are retained from an earlier internal project name.

Expected output: new run ID (timestamp plus random suffix), identical statistical results (seed 2026, exact enumeration, no Monte Carlo step), and 111 of 111 automated checks passed. The verified run took about two minutes on Kaggle with fresh downloads. Orthology and enrichment steps depend on live web services, so a run will fail or degrade if those services are unreachable; failures are logged in `provenance/issues.csv` and `provenance/api_errors.csv`.

---

## 8. Verification and reproducibility record

| Item | Result |
|---|---|
| Unit tests of statistical helpers against SciPy or brute force | 28 of 28 passed |
| Post-run scientific-consistency checks | 38 of 38 passed |
| Output-integrity checks | 58 of 58 passed |
| Numerical reproduction checks against a reference run | 15 of 15 passed |
| Fatal issues | 0 (2 warnings: the flagged RR-23 soleus samples; 1 recorded limitation: shared animals across tissues) |
| First run | `20261215T101252Z_dc538b`, inputs partly served from cache |
| Verification run (this repository) | `20261215T113204Z_cd3e23`, all 40 input files downloaded fresh |
| Input integrity | SHA-256 of all 40 files identical between the two runs, equal to the manifest |
| Result stability | `sample_level_validation.csv` identical between the two runs (maximum absolute difference 0.0) |
| Compute | 24 of 24 scorings and 16 of 16 permutation tests on CPU; CPU median 1.51 ms versus CUDA median 2.07 ms for the largest real matrix (13,770 elements), maximum numerical discrepancy 1.94e-16 |

The second run is the independent check. The first run's reproduction checks used the same cached inputs and therefore only show determinism.

Environment of the verified run: Python 3.13.16, NumPy 2.1.3, pandas 2.3.3, SciPy 1.16.3, Matplotlib 3.10.0, requests 2.34.2, PyArrow 23.0.1, PyTorch 2.11.0+cu130, Tesla T4.

---

## 9. Limitations

1. **Small cohorts.** 4 vs 4 (RR-4), 2 vs 4 (HLU) and 3 vs 3 per stratum (OSD-684) give discrete P values and wide intervals. A 2 vs 4 design cannot reach P < 0.05 whatever the effect.
2. **Non-independent tissues.** RR-1 muscles share the same 12 mice and RR-23 muscles share the same 18 mice, so multi-muscle comparisons within a mission are not independent. No signature-by-muscle interaction was tested; the soleus versus quadriceps contrast is descriptive.
3. **RR-23 confounding.** Group is perfectly confounded with dissection date and live-return reloading.
4. **Habitat clustering.** Two habitats per group cannot be separated from group assignment, so analysis is at the animal level.
5. **Processed data only.** GeneLab DESeq2 and normalised-count products are used without uniform raw-read reprocessing.
6. **No Zeitgeber time.** Time of day at euthanasia is not recorded, so clock effects and sampling-phase offsets cannot be separated.
7. **Database ascertainment.** ORA assumes gene independence and STRING reflects literature and database bias. Neither is experimental validation.
8. **No preregistration.** The primary endpoint (RR-4) was designated in code, the code was developed iteratively, a reference run preceded the final run, and the RR-4 data had been published before this analysis.
9. **Selected studies.** The 12 studies were chosen by the authors; other eligible muscle datasets (for example RR-5, OSD-401) are not represented, and the pattern of positive and negative results is not exhaustive.
10. **Distributional assumptions.** Hedges' g confidence intervals assume approximately normal scores with equal variance, which cannot be checked with 2 to 9 units per group. Wilson intervals for directional agreement treat correlated genes as independent. Both are descriptive.

Prospective validation on held-out cohorts specified before analysis (for example RR-5, OSD-401, or further RR-23 muscles) or on time-of-day-matched data is required before any confirmatory claim.

---

## 10. Supplementary data mapping

The manuscript refers to Supplementary Data 1 to 6. They are provided here as renamed copies of files in `results/`.

| Supplementary Data | Content | File in `supplementary/` | Original file |
|---|---|---|---|
| 1 | Gene lists for S1, S2, S3, S1_noclock | `SD1_S1_signature.csv`, `SD1_S2_signature.csv`, `SD1_S3_signature.csv`, `SD1_S1_noclock_signature.csv` | `results/tables/S1_signature.csv`, `S2_signature.csv`, `S3_signature.csv`, `S1_noclock_signature.csv` |
| 2 | Sample-level signature scores | `SD2_sample_scores.csv` | `results/tables/sample_scores.csv` |
| 3 | Validation statistics, all 16 tests | `SD3_validation_statistics.csv` | `results/tables/sample_level_validation.csv` |
| 4 | RR-23 three-group effect sizes | `SD4_rr23_three_group_effects.csv` | `results/tables/rr23_three_group_pairwise_effects_descriptive.csv` |
| 5 | All pathway over-representation results | `SD5_pathway_overrepresentation.csv` | `results/tables/S1_pathway_overrepresentation_all_terms.csv` |
| 6 | Input manifest with sizes and SHA-256 | `SD6_input_file_manifest.csv` | `results/provenance/input_files.csv` |

---

## 11. External resources and software

| Resource | Use | Link |
|---|---|---|
| NASA OSDR | All source data and metadata | https://osdr.nasa.gov |
| Ensembl release 116 (archive) | One-to-one mouse-human orthology | https://jun2026.archive.ensembl.org |
| Ensembl REST | Orthology fallback | https://rest.ensembl.org |
| STRING v12.5 | Protein interaction enrichment | https://version-12-5.string-db.org |
| Enrichr | Gene-set libraries (GO BP 2023, Reactome 2022, KEGG 2019 Mouse, WikiPathways 2019 Mouse) | https://maayanlab.cloud/Enrichr/ |
| GEO | Original HLU data (GSE237099) | https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE237099 |

Software: NumPy, pandas, SciPy, statsmodels, Matplotlib, requests, PyArrow, and optionally PyTorch for the GPU benchmark.

---

## 12. Citation, license and disclaimer

**Citation.** Use `CITATION.cff` (GitHub shows a "Cite this repository" button). After the first release is archived on Zenodo, add the DOI there and in the manuscript's Code availability and Data availability sections. Cite the manuscript once published.

**License.** Code is released under the MIT License (see `LICENSE`). Derived tables, figures, reports, provenance records, and supplementary outputs in `results/` and `supplementary/` are licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0; see `LICENSE`). Source data remain subject to the terms of NASA OSDR and the original investigators.

**Disclaimer.** This work is not endorsed by NASA or by the investigators who generated the source datasets. Results are research outputs on public data. They are not medical advice and make no clinical claim.

**Use of language models.** A large language model (Claude, Anthropic) was used to assist with language editing, LaTeX formatting and cross-checking of reported values against analysis outputs. The model is not an author and did not generate data. The authors ran and inspected the analyses and take responsibility for the content.

**Acknowledgements.** We thank the investigators who generated and openly released the source datasets and the NASA Open Science Data Repository teams.

**Issues and contact.** Please open a GitHub issue for questions, corrections or reproduction problems.
