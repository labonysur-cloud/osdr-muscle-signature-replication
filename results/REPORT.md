# osdr-muscle-signature-replication — scientific run report

Run `20261215T113204Z_cd3e23` · 2026-12-15T11:34:08+00:00 · osdr-muscle-signature-replication 2026-12-15

**Recommended manuscript title:** *Limited cross-mission reproducibility and muscle-dependent heterogeneity of a spaceflight-associated skeletal-muscle transcriptomic signature in mice: a secondary analysis of NASA OSDR RNA-seq data.*

## 1. Scope and claims policy
Secondary analysis of NASA GeneLab/OSDR **processed** RNA-seq products (GeneLab DESeq2 tables and normalized counts). No FASTQ reprocessing, alignment or DESeq2 refitting was performed. The results are transcriptomic associations. They do not demonstrate muscle atrophy, function, longevity, astronaut risk or therapeutic efficacy. Database results (Enrichr, STRING, Ensembl) are prior knowledge, not experimental validation. No external preregistration exists.

## 2. Run status
Issues: {'FATAL': 0, 'WARNING': 2, 'OPTIONAL_FAILURE': 0, 'LIMITATION': 1}. Statistical unit tests: 28 passed, 0 not run, 0 failed.
Research computations by device: {'score_cuda': 0, 'score_cpu': 24, 'permutation_exact_cpu': 16, 'permutation_monte_carlo_cpu': 0}. CUDA available: True (Tesla T4).

## 3. Experimental design audit
| key | n_samples | n_units | units_case | units_control | unit_sources | block_status |
|---|---|---|---|---|---|---|
| gastroc_101 | 12 | 12 | 6 | 6 | isa_source_name | not_recorded |
| soleus_104 | 12 | 12 | 6 | 6 | isa_source_name | not_recorded |
| quad_103 | 12 | 12 | 6 | 6 | isa_source_name | not_recorded |
| ta_105 | 12 | 12 | 6 | 6 | isa_source_name | not_recorded |
| quad_326 | 8 | 8 | 4 | 4 | isa_source_name | not_recorded |
| soleus_770 | 18 | 18 | 9 | 9 | isa_source_name | confounded |
| quad_666 | 18 | 18 | 9 | 9 | isa_source_name | confounded |
| hlu_876 | 6 | 6 | 2 | 4 | isa_source_name | not_recorded |
| human_young | 6 | 6 | 3 | 3 | isa_source_name | not_recorded |
| human_old | 6 | 6 | 3 | 3 | isa_source_name | not_recorded |
| skin_243 | 19 | 19 | 9 | 10 | isa_source_name | confounded |
| liver_245 | 20 | 20 | 10 | 10 | isa_source_name | confounded |
| liver_379 | 20 | 20 | 10 | 10 | isa_source_name | confounded |

Tissue overlap between cohorts (shared units = same animals):
| set | cohort_a | cohort_b | shared_units |
|---|---|---|---|
| RR-1 muscles | gastroc_101 | soleus_104 | 12 |
| RR-1 muscles | gastroc_101 | quad_103 | 12 |
| RR-1 muscles | gastroc_101 | ta_105 | 12 |
| RR-1 muscles | soleus_104 | quad_103 | 12 |
| RR-1 muscles | soleus_104 | ta_105 | 12 |
| RR-1 muscles | quad_103 | ta_105 | 12 |
| RR-23 muscles | soleus_770 | quad_666 | 18 |


## 4. Signatures
RR-1 S1 universe: 14,570 genes. Sizes: S1=145 (93 up/52 down); S2=510 (300 up/210 down); S3=288 (141 up/147 down); S1_noclock=137 (90 up/47 down).
S1 threshold sensitivity (genes): FDR 0.01/|LFC|≥0.0: 77, FDR 0.01/|LFC|≥0.5: 44, FDR 0.01/|LFC|≥1.0: 11, FDR 0.05/|LFC|≥0.0: 145, FDR 0.05/|LFC|≥0.5: 61, FDR 0.05/|LFC|≥1.0: 15, FDR 0.1/|LFC|≥0.0: 232, FDR 0.1/|LFC|≥0.5: 79, FDR 0.1/|LFC|≥1.0: 17.
S1 and S2 are selected within the same RR-1 animals. Cross-tissue agreement within RR-1 is therefore not independent replication.

## 5. Primary candidate endpoint (F1): S1 score, RR-4 quadriceps
4 flight vs 4 ground units; 144 genes scored.
Difference (flight − ground) = 0.4833; Hedges' g = 2.388 (95% CI 0.56 to 4.13, noncentral t, assumes normality);
AUC = 1.000 (Newcombe 95% CI 0.582–1.000); Hodges–Lehmann shift = 0.479 (exact CI 0.079 to 0.848 at 97.1% achieved confidence).
Exact permutation (70 allocations, unrestricted): two-sided p = 0.0286, one-sided p = 0.0143; minimum attainable two-sided p = 0.0286. Collection design: not_recorded.
**Interpretation:** Complete separation was observed. This is the smallest p-value the 4-vs-4 design can produce. AUC = 1 in 8 animals does not imply perfect real-world classification. The effect-size intervals are wide. The estimand is the whole flight-condition package compared with the ground package.

## 6. Secondary spaceflight tests (F2; BH within family)
| signature | cohort | n_case_units | n_control_units | genes_used | score_difference_case_minus_control | hedges_g | hedges_g_ci_low | hedges_g_ci_high | auc | p_two_sided | p_bh_within_family | direction_vs_signature | collection_design |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| S2 | RR-4 quadriceps | 4 | 4 | 496 | 0.2662 | 1.207 | -0.2072 | 2.548 | 0.875 | 0.1143 | 0.2286 | concordant | not_recorded |
| S3 | RR-4 quadriceps | 4 | 4 | 288 | 0.2092 | 1.007 | -0.3541 | 2.301 | 0.875 | 0.1429 | 0.2286 | concordant | not_recorded |
| S1 | RR-23 soleus | 9 | 9 | 145 | 0.00231 | 0.01174 | -0.8684 | 0.8915 | 0.4321 | 0.981 | 0.981 | concordant | confounded |
| S2 | RR-23 soleus | 9 | 9 | 510 | 0.1691 | 1.355 | 0.343 | 2.334 | 0.8395 | 0.009502 | 0.02534 | concordant | confounded |
| S3 | RR-23 soleus | 9 | 9 | 288 | 0.02807 | 0.2406 | -0.6469 | 1.121 | 0.5802 | 0.5921 | 0.6767 | concordant | confounded |
| S1 | RR-23 quadriceps | 9 | 9 | 145 | -0.1496 | -0.5984 | -1.493 | 0.314 | 0.3951 | 0.2051 | 0.2735 | reversed | confounded |
| S2 | RR-23 quadriceps | 9 | 9 | 510 | -0.1773 | -1.32 | -2.294 | -0.3136 | 0.1358 | 0.005224 | 0.0209 | reversed | confounded |
| S3 | RR-23 quadriceps | 9 | 9 | 288 | -0.2885 | -1.686 | -2.721 | -0.6139 | 0.07407 | 0.001399 | 0.01119 | reversed | confounded |

Direction "reversed" means the flight-minus-control score runs opposite to the RR-1 signature direction. Reversed results are kept. In RR-23, group is confounded with dissection day (Flight 2021-01-14, the day after live return; Habitat GC 2021-01-17), so a significant RR-23 result cannot be attributed to spaceflight alone.

## 7. Hindlimb-unloading analogue (F3)
| signature | n_case_units | n_control_units | score_difference_case_minus_control | hedges_g | p_two_sided | p_bh_within_family | min_attainable_p_two_sided |
|---|---|---|---|---|---|---|---|
| S1 | 2 | 4 | -0.2855 | -4.415 | 0.06667 | 0.06667 | 0.06667 |
| S2 | 2 | 4 | -0.2427 | -2.234 | 0.06667 | 0.06667 | 0.06667 |
| S3 | 2 | 4 | -0.3908 | -3.743 | 0.06667 | 0.06667 | 0.06667 |

HLU is a terrestrial analogue, not spaceflight. When the minimum attainable p exceeds 0.05, the design cannot reach conventional significance whatever the data.

## 8. Circadian sensitivity
S1_noclock (S1 without clock genes):
| cohort | genes_used | score_difference_case_minus_control | hedges_g | auc | p_two_sided |
|---|---|---|---|---|---|
| RR-4 quadriceps | 136 | 0.453 | 2.417 | 1 | 0.02857 |
| RR-23 soleus | 137 | -0.06801 | -0.3311 | 0.3704 | 0.4748 |
| RR-23 quadriceps | 137 | -0.2239 | -0.9129 | 0.3457 | 0.05751 |
| Hindlimb unloading gastrocnemius | 136 | -0.2727 | -4.786 | 0 | 0.06667 |

In RR-4, the 8 clock genes contribute 0.0555 of the total S1 difference 0.4833 (11.5%), from 5.6% of the scored genes.
Circadian antiphase index (descriptive):
| cohort | mean_log2fc_positive_arm | mean_log2fc_negative_arm_outputs | antiphase_index | clock_genes_padj_lt_fdr |
|---|---|---|---|---|
| RR-1 gastrocnemius | 1.016 | -0.8512 | 1.867 | 9 |
| RR-1 soleus | 0.6203 | -0.7605 | 1.381 | 15 |
| RR-1 quadriceps | 0.8168 | -1.019 | 1.836 | 15 |
| RR-1 tibialis anterior | 0.9152 | -1.107 | 2.022 | 16 |
| RR-4 quadriceps | 0.7595 | -0.7997 | 1.559 | 4 |
| RR-23 soleus | 1.102 | -0.2313 | 1.333 | 11 |
| RR-23 quadriceps | 0.6422 | -0.403 | 1.045 | 8 |
| Hindlimb unloading gastrocnemius | -0.06793 | 0.2767 | -0.3446 | 6 |
| Human tissue-chip, donors 21-40 y | 0.1624 | 0.1458 | 0.01656 | 6 |
| Human tissue-chip, donors 65-80 y | 0.01413 | 0.8903 | -0.8761 | 12 |
| RR-6 dorsal skin | 1.196 | -0.5656 | 1.761 | 8 |
| RR-6 liver | 2.166 | -0.867 | 3.033 | 9 |
| RR-8 liver (10-12 wk) | 1.229 | -0.5456 | 1.774 | 1 |

A positive index (BMAL1/CLOCK/NPAS2 up, PER/DBP/NR1D down) is what a circadian sampling-phase offset or an altered clock state would produce. These data cannot tell the two apart without time-of-day records, so circadian findings are not interpreted as muscle-specific spaceflight biology.

## 9. RR-23 three-group description (no p-values)
| key | signature | contrast | difference | hedges_g |
|---|---|---|---|---|
| soleus_770 | S1 | Flight minus Habitat ground control | 0.04372 | 0.2518 |
| soleus_770 | S1 | Flight minus Vivarium ground control | -0.2578 | -1.854 |
| soleus_770 | S1 | Habitat ground control minus Vivarium ground control | -0.3015 | -1.723 |
| soleus_770 | S2 | Flight minus Habitat ground control | 0.1761 | 1.598 |
| soleus_770 | S2 | Flight minus Vivarium ground control | 0.05698 | 0.4135 |
| soleus_770 | S2 | Habitat ground control minus Vivarium ground control | -0.1191 | -0.8425 |
| soleus_770 | S3 | Flight minus Habitat ground control | 0.05607 | 0.5306 |
| soleus_770 | S3 | Flight minus Vivarium ground control | -0.1267 | -0.8156 |
| soleus_770 | S3 | Habitat ground control minus Vivarium ground control | -0.1828 | -1.205 |
| quad_666 | S1 | Flight minus Habitat ground control | -0.1233 | -0.5325 |
| quad_666 | S1 | Flight minus Vivarium ground control | -0.4172 | -2.094 |
| quad_666 | S1 | Habitat ground control minus Vivarium ground control | -0.2938 | -1.342 |
| quad_666 | S2 | Flight minus Habitat ground control | -0.163 | -1.308 |
| quad_666 | S2 | Flight minus Vivarium ground control | -0.3092 | -2.24 |
| quad_666 | S2 | Habitat ground control minus Vivarium ground control | -0.1462 | -1.436 |
| quad_666 | S3 | Flight minus Habitat ground control | -0.2628 | -1.652 |
| quad_666 | S3 | Flight minus Vivarium ground control | -0.5282 | -3.518 |
| quad_666 | S3 | Habitat ground control minus Vivarium ground control | -0.2654 | -2.137 |

## 10. Gene-level direction agreement (descriptive)
| signature | key | n_overlap | direction_agreement | agreement_wilson_low | agreement_wilson_high | agreement_expected_from_sign_balance |
|---|---|---|---|---|---|---|
| S1 | quad_326 | 144 | 0.7222 | 0.644 | 0.7889 | 0.4919 |
| S1 | soleus_770 | 145 | 0.4897 | 0.4096 | 0.5702 | 0.5407 |
| S1 | quad_666 | 145 | 0.4345 | 0.3565 | 0.5158 | 0.4991 |
| S1 | hlu_876 | 144 | 0.4097 | 0.3328 | 0.4914 | 0.4957 |
| S2 | quad_326 | 496 | 0.6391 | 0.5959 | 0.6802 | 0.4956 |
| S2 | soleus_770 | 510 | 0.5667 | 0.5233 | 0.609 | 0.5253 |
| S2 | quad_666 | 510 | 0.4294 | 0.3871 | 0.4727 | 0.4994 |
| S2 | hlu_876 | 486 | 0.4095 | 0.3666 | 0.4537 | 0.4975 |
| S3 | quad_326 | 288 | 0.6111 | 0.5537 | 0.6656 | 0.5006 |
| S3 | soleus_770 | 288 | 0.5174 | 0.4598 | 0.5745 | 0.4968 |
| S3 | quad_666 | 288 | 0.3958 | 0.3411 | 0.4533 | 0.4999 |
| S3 | hlu_876 | 288 | 0.3611 | 0.3078 | 0.4181 | 0.4995 |

## 11. Orthology and human tissue-chip (in vitro, descriptive)
| gene_set | status | genes |
|---|---|---|
| ORA background | no_human_ortholog | 2427 |
| ORA background | non_one2one_only | 511 |
| ORA background | not_in_release | 38 |
| ORA background | one2one | 11594 |
| S1 | no_human_ortholog | 14 |
| S1 | non_one2one_only | 1 |
| S1 | one2one | 130 |

| key | cohort | n_one_to_one_orthologs | n_tested_in_human | n_direction_concordant | fraction_direction_concordant | wilson_low | wilson_high | median_aligned_log2fc | n_concordant_padj_lt_fdr | n_discordant_padj_lt_fdr | interpretation |
|---|---|---|---|---|---|---|---|---|---|---|---|
| human_young | Human tissue-chip, donors 21-40 y | 130 | 126 | 59 | 0.4683 | 0.3834 | 0.555 | -0.06469 | 18 | 25 | in-vitro, 3 vs 3; descriptive only |
| human_old | Human tissue-chip, donors 65-80 y | 130 | 126 | 61 | 0.4841 | 0.3986 | 0.5706 | -0.03299 | 21 | 20 | in-vitro, 3 vs 3; descriptive only |

Direction agreement near 50% gives no support for cross-species concordance. This is an in-vitro myobundle model with 3 vs 3 per stratum.

## 12. Exploratory enrichment
| mapping_mode | library | gene_list | terms_tested | terms_with_overlap | significant_bh | significant_global_bh |
|---|---|---|---|---|---|---|
| mouse_symbol | KEGG_2019_Mouse | all | 300 | 133 | 0 | 0 |
| mouse_symbol | KEGG_2019_Mouse | down | 300 | 55 | 0 | 0 |
| mouse_symbol | KEGG_2019_Mouse | up | 300 | 112 | 0 | 0 |
| mouse_symbol | WikiPathways_2019_Mouse | all | 167 | 68 | 0 | 0 |
| mouse_symbol | WikiPathways_2019_Mouse | down | 167 | 31 | 0 | 0 |
| mouse_symbol | WikiPathways_2019_Mouse | up | 167 | 52 | 0 | 0 |
| orthology_one2one | GO_Biological_Process_2023 | all | 4454 | 935 | 0 | 0 |
| orthology_one2one | GO_Biological_Process_2023 | down | 4454 | 549 | 0 | 0 |
| orthology_one2one | GO_Biological_Process_2023 | up | 4454 | 535 | 0 | 0 |
| orthology_one2one | Reactome_2022 | all | 1616 | 379 | 1 | 0 |
| orthology_one2one | Reactome_2022 | down | 1616 | 190 | 0 | 0 |
| orthology_one2one | Reactome_2022 | up | 1616 | 242 | 1 | 0 |
| uppercase_symbol_legacy | GO_Biological_Process_2023 | all | 4523 | 965 | 0 | 0 |
| uppercase_symbol_legacy | GO_Biological_Process_2023 | down | 4523 | 552 | 2 | 0 |
| uppercase_symbol_legacy | GO_Biological_Process_2023 | up | 4523 | 574 | 0 | 0 |
| uppercase_symbol_legacy | Reactome_2022 | all | 1617 | 389 | 2 | 0 |
| uppercase_symbol_legacy | Reactome_2022 | down | 1617 | 189 | 0 | 0 |
| uppercase_symbol_legacy | Reactome_2022 | up | 1617 | 256 | 1 | 0 |

Primary-mode terms with BH < 0.05:
| mapping_mode | library | gene_list | term | overlap | fold_enrichment | p_value | padj_within_list_library | padj_global_within_mapping_mode |
|---|---|---|---|---|---|---|---|---|
| orthology_one2one | Reactome_2022 | all | BMAL1:CLOCK,NPAS2 Activates Circadian Gene Expression R-HSA-1368108 | 5 | 18.57 | 5.892e-06 | 0.009521 | 0.1073 |
| orthology_one2one | Reactome_2022 | up | BMAL1:CLOCK,NPAS2 Activates Circadian Gene Expression R-HSA-1368108 | 4 | 23.27 | 2.331e-05 | 0.03767 | 0.1415 |

The libraries overlap heavily and terms are correlated. These results generate hypotheses only.

## 13. STRING
STRING 12.5: 133 nodes, 76 edges vs 33 expected, PPI-enrichment p = 7.54e-11 (required_score 400). Edge table: 76 edges; 51 with experimental-channel evidence, 35 with curated-database evidence, 1 text-mining only.

## 14. Limitations
1. Small cohorts: RR-4 has 4 vs 4 animals, HLU 2 vs 4, and the human strata 3 vs 3. Exact p-values are discrete and intervals are wide.
2. RR-1 tissues share animals (S1/S2 selection is within-animal). The RR-23 soleus and quadriceps also come from the same animals.
3. RR-23 group is confounded with dissection day and with time since live return. Flight animals were dissected about one day after splashdown, so Earth re-loading may already have begun. RR-1 and RR-4 flight carcasses were preserved on orbit. The missions differ in sex (RR-1 female, RR-4 and RR-23 male), age, duration and preservation protocol.
4. Housing (two habitats per group) is a cluster that cannot be separated from group. Animals are treated as the units.
5. Results come from processed DESeq2/normalized-count products. GeneLab pipeline choices are inherited.
6. The circadian phase at sampling is unknown, and clock genes are a substantial part of S1.
7. ORA assumes gene independence and depends on symbol and ortholog mapping. STRING reflects database ascertainment.
8. Raw NASA inputs are not bundled. They are identified by URL, manifest date, size and SHA-256 in `provenance/input_files.csv`.

## 15. Prior work and novelty (checked against the literature; see the audit document)
* Chakraborty et al. 2020, *JBMR* 35:2049, doi:10.1002/jbmr.4102: RR-4 male C57BL/6J quadriceps, RNA-seq of 4 FLT vs 4 ground mice. PER2 and PER3 are among the 19 FDR-significant genes. **The primary validation cohort is already published.**
* Camera et al. 2024, *Sci Rep* 14:13098, doi:10.1038/s41598-024-57948-5: used OSD-99/101/103/104/105 (RR-1 muscles) for aging/frailty signatures.
* Malhan et al. 2023, *npj Microgravity*, doi:10.1038/s41526-023-00273-4: clock-dependent dysregulation of skeletal-muscle gene expression in spaceflight.
* Ganti 2026, Research Square preprint, doi:10.21203/rs.3.rs-10767893/v1: a cross-mission OSDR analysis with ISA Source Name animal-level averaging and random effects. It reports heterogeneous muscle mitochondrial effects across RR-1, RR-4, RR-5 and RR-23.
* Polo et al. 2020, *iScience*, doi:10.1016/j.isci.2020.101733: sample-collection and preservation protocols can outweigh flight effects in rodent RNA-seq.
A defensible contribution has to come from transparent cross-mission *testing* of a fixed signature, with its failures reported, rather than from a new gene list.

## 16. Runtime warnings and issues
| level | stage | message |
|---|---|---|
| WARNING | sample_qc | soleus_770/RR23_R-SLS_FLT_F3: low inter-sample correlation (robust z=-8.8); retained, flagged |
| WARNING | sample_qc | soleus_770/RR23_R-SLS_FLT_F9: low inter-sample correlation (robust z=-4.6); retained, flagged |
| LIMITATION | design | Tissues within RR-1 (and within RR-23) share animals; cross-tissue concordance is within-animal, not independent replication |


## 17. Publication-readiness statement
This run is a transparent, reproducible secondary-analysis foundation. It does **not** establish Q1 readiness. The primary cohort is 4 vs 4 and already published. RR-23 does not replicate S1 and shows muscle-dependent reversals under a collection-day-confounded design. The human evidence is in vitro and near 50% concordant. Independent validation, such as RR-5 (OSD-401) and other RR-23 muscles specified *before* analysis, or new data, is required before any confirmatory claim.
