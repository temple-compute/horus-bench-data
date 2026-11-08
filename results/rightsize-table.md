| family | partition | old cpus / GB | new cpus / GB | measured cores | peak GB | source |
|---|---|---|---|---|---|---|
| gtf_filtered | compute | 1 / 6 | 1 / 2 | 0.17 | 0.07 | series |
| faidx | compute | 1 / 6 | 1 / 2 | 0.54 | 0.05 | series |
| cat_fastq | compute | 1 / 6 | 1 / 2 | 0.40 | 0.04 | time -v |
| lint_raw | compute | 2 / 12 | 1 / 2 | 0.59 | 0.12 | series |
| fastqc_raw | compute | 2 / 12 | 2 / 6 | 1.90 | 3.43 | series |
| trimgalore | compute | 8 / 4 | 8 / 2 | 2.29 | 0.12 | series, override |
| lint_trimmed | compute | 2 / 12 | 1 / 2 | 0.95 | 0.12 | series |
| subsample | compute | 1 / 6 | 1 / 2 | 0.47 | 0.08 | series |
| salmon_strand | compute | 6 / 36 | 1 / 2 | 0.63 | 0.07 | series |
| star_align | highmem | 8 / 58 | 8 / 58 | 4.27 | 35.29 | series, override |
| salmon_quant | compute | 6 / 36 | 6 / 13 | 5.55 | 8.64 | series |
| salmon_bam | compute | 6 / 36 | 3 / 3 | 3.32 | 1.90 | series |
| sort | compute | 6 / 36 | 4 / 9 | 4.00 | 5.38 | series |
| sort_index | compute | 2 / 12 | 1 / 2 | 1.41 | 0.09 | series |
| sort_flagstat | compute | 1 / 6 | 1 / 2 | 0.92 | 0.06 | series |
| sort_idxstats | compute | 1 / 6 | 1 / 2 | 0.50 | 0.06 | series |
| sort_stats | compute | 1 / 6 | 1 / 2 | 0.95 | 0.08 | series |
| markdup | compute | 6 / 36 | 1 / 29 | 1.07 | 19.08 | series |
| md_index | compute | 2 / 12 | 2 / 2 | 1.61 | 0.09 | series |
| md_flagstat | compute | 1 / 6 | 1 / 2 | 0.95 | 0.06 | series |
| md_idxstats | compute | 1 / 6 | 1 / 2 | 0.60 | 0.06 | series |
| md_stats | compute | 1 / 6 | 1 / 2 | 0.96 | 0.06 | series |
| stringtie | compute | 6 / 36 | 1 / 2 | 1.44 | 0.96 | series |
| cov_fw | compute | 1 / 6 | 1 / 3 | 0.94 | 1.93 | series |
| cov_rev | compute | 1 / 6 | 1 / 3 | 0.95 | 1.93 | series |
| cov_both | compute | 1 / 6 | 1 / 4 | 0.95 | 2.29 | series |
| clip_fw | compute | 6 / 36 | 1 / 2 | 0.95 | 0.06 | series |
| clip_rev | compute | 6 / 36 | 1 / 2 | 0.97 | 0.06 | series |
| clip_both | compute | 6 / 36 | 1 / 2 | 0.98 | 0.06 | series |
| bigwig_fw | compute | 1 / 6 | 1 / 2 | 0.94 | 0.10 | series |
| bigwig_rev | compute | 1 / 6 | 1 / 2 | 0.93 | 0.09 | series |
| bigwig_both | compute | 1 / 6 | 1 / 2 | 0.94 | 0.14 | series |
| featurecounts | compute | 6 / 36 | 2 / 2 | 2.34 | 0.31 | series |
| biotype | compute | 1 / 6 | 1 / 2 | 0.75 | 0.13 | time -v |
| qualimap_sort | compute | 6 / 36 | 5 / 9 | 4.73 | 5.37 | series |
| qualimap | compute | 6 / 36 | 1 / 16 | 1.05 | 10.58 | series |
| dupradar | compute | 1 / 6 | 1 / 2 | 0.94 | 0.59 | series |
| rseqc_bamstat | compute | 6 / 36 | 1 / 2 | 0.99 | 0.09 | series |
| rseqc_infer | compute | 6 / 36 | 1 / 2 | 1.17 | 0.12 | series |
| rseqc_innerdist | compute | 6 / 36 | 1 / 2 | 1.02 | 0.97 | series |
| rseqc_junc_annot | compute | 6 / 36 | 1 / 2 | 1.01 | 0.18 | series |
| rseqc_junc_sat | compute | 6 / 36 | 1 / 2 | 1.01 | 0.57 | series |
| rseqc_readdist | compute | 6 / 36 | 1 / 2 | 1.00 | 1.09 | series |
| rseqc_readdup | compute | 6 / 36 | 1 / 8 | 0.99 | 4.70 | series |
| ss_tx2gene | compute | 1 / 6 | 1 / 2 | 0.93 | 0.13 | series |
| ss_tximport | compute | 6 / 36 | 1 / 2 | 0.98 | 1.32 | series |
| ss_se_gene | compute | 6 / 36 | 1 / 2 | 1.01 | 0.81 | series |
| ss_se_tx | compute | 6 / 36 | 1 / 2 | 1.00 | 0.89 | series |
| ss_deseq2 | compute | 6 / 36 | 1 / 2 | 1.24 | 0.80 | series |
| ps_tx2gene | compute | 1 / 6 | 1 / 2 | 0.95 | 0.13 | series |
| ps_tximport | compute | 6 / 36 | 1 / 2 | 0.98 | 1.24 | series |
| ps_se_gene | compute | 6 / 36 | 1 / 2 | 1.01 | 0.80 | series |
| ps_se_tx | compute | 6 / 36 | 1 / 2 | 1.00 | 0.89 | series |
| ps_deseq2 | compute | 6 / 36 | 1 / 2 | 1.22 | 0.82 | series |
| mqc_inputs | compute | 1 / 6 | 1 / 2 | 0.26 | 0.07 | series |
| multiqc | compute | 1 / 6 | 1 / 2 | 0.28 | 1.15 | series |
