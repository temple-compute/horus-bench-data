# Horus vs Nextflow: nf-core/rnaseq benchmark

[![Run on Horus](https://img.shields.io/badge/Run%20on-Horus-0b7285)](https://os.templecompute.com/library/nf-core-rnaseq-53d4f3?utm_source=github&utm_medium=readme_badge&utm_content=bench_data)

**On nf-core/rnaseq 3.27.0, Horus with right-sized tasks finished 35% faster and 32% cheaper than Nextflow with nf-core default resources, on the same Slurm cluster, with the same data and containers.**

The key outputs were byte-identical. This repository holds the run data behind those numbers.

Write-up: [nf-core/rnaseq Benchmark: 35% Faster, 32% Cheaper](https://templecompute.com/blog/nf-core-rnaseq-benchmark/)

## Results

| Run | Resources | Wall time | Run cost | CPU-h requested | CPU-h used | Mean queue wait | Node-hours |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Nextflow, run 1 | nf-core labels | 8,908 s | $9.54 | 66.9 | 29.4 | 567 s | 10.47 |
| Nextflow, run 2 | nf-core labels | 8,626 s | $9.31 | 65.1 | 29.2 | 551 s | 10.24 |
| Horus, same sizes | nf-core labels | 8,210 s | $8.83 | 62.2 | 28.1 | 468 s | 9.74 |
| **Horus, right-sized** | **measured** | **5,739 s** | **$6.38** | **47.4** | **30.0** | **53 s** | **7.40** |

Horus right-sized compared with the Nextflow mean (8,767 s, $9.43): **34.5% less wall time and 32.3% less cost**. Per sample, that is $0.53 compared with $0.79.

Even at the same resource requests as Nextflow, Horus finished up to 7.8% faster and 7.4% cheaper.

## Where the time went

Horus measures every task in every run: mean CPU cores, peak memory and wall time. nf-core's default labels requested 65-67 CPU-hours for jobs that used about 29. That is 2.2 to 2.3 times the CPU the pipeline needed, so tasks sat in the Slurm queue waiting for space they never used.

Sizing each step from one measured Horus run had these effects:

- Requested CPU-hours: 62 → 47
- Mean queue wait: 468 s → 53 s
- Compute node utilisation: 16% → 30%
- Node-hours: 9.7 → 7.4

The sizing rule: CPUs = rounded mean cores used (minimum 1), and memory = 1.5 × measured peak (minimum 2 GB). No task ran out of memory. See [`results/rightsize-table.md`](results/rightsize-table.md) for every process.

## Outputs match

The concordance reports are in [`results/concordance/`](results/concordance/).

- **Byte-identical:** Salmon gene and transcript tables (both routes), all 12 featureCounts summaries, all 36 bigWig coverage tracks.
- **Every metric equal:** STAR `Log.final.out` and Picard duplicate metrics.
- **MultiQC general stats:** equal to the 14th significant digit.

## Method

| | |
| --- | --- |
| Pipeline | nf-core/rnaseq 3.27.0 |
| Engines | Nextflow 26.10.4; Horus (horus-runtime 0.8.7.post87, commit ab6b06b; horus-slurm 0.6.2; horus-singularity 0.4.0) running a native port of the pipeline |
| Data | 12 human RNA-seq samples, 15M read pairs each: GM12878, K562, MCF7, H1 (nf-core `test_full`), HPF, HCM (ENA) |
| Reference | GENCODE v46, GRCh38 |
| Cluster | AWS ParallelCluster 3.16.2, eu-west-1, Slurm, on-demand nodes |
| Head node | m7i.large |
| Queues | `compute`: up to 3 × m7i.4xlarge; `highmem`: up to 4 × r7i.2xlarge |
| Containers | Apptainer 1.5.5, identical images for both engines |
| Storage | FSx for Lustre SCRATCH_2, 1.2 TB, shared by both engines |
| Start | Cold: no warm nodes, no cache |
| Cost | Each node billed from launch to termination (including the 5-minute idle scale-down), plus the head node and FSx for the duration of the run |

The Horus port is in the open [Pantheon workflow library](https://github.com/temple-compute/pantheon/tree/main/workflows/nf-core-ports/w02-rnaseq), including the right-sized configuration.

## Files

```
results/
  runs.csv                # one row per run: wall time, cost, CPU-hours, queue wait, node-hours
  runs.json               # full per-run report, including per-queue node-hours and cost
  rightsize-table.md      # per-process request before and after sizing, with measured use
  concordance/            # output comparison of each Horus run against each Nextflow run
  slurm/
    jobs-nextflow-2.txt        # scontrol show job record for every Slurm job, one per line
    jobs-horus-same-sizes.txt
    jobs-horus-right-sized.txt
    instances.tsv              # EC2 instance states sampled during the session: epoch, instance, type, launch time, state
runs/
  trace.config            # extra trace fields used for both Nextflow runs
  nextflow-1/             # Nextflow launch.txt, resolved params.json, trace.txt and execution report.html
  nextflow-2/
  horus-same-sizes/       # Horus per-task resource_report.json
  horus-right-sized/
```

## Queue wait from Slurm's own records

Queue wait is `StartTime - SubmitTime` from Slurm's job records (`scontrol show job`), captured for every job. The records in [`results/slurm/`](results/slurm/) cover Nextflow run 2 and both Horus runs, which ran in the same cluster session. Averaging them gives the table's 551 s, 468 s and 53 s. Median wait went from 248 s (Nextflow) to 1 s (Horus, right-sized), and 443 of the 500 right-sized jobs started on Slurm's main scheduling pass.

## Run it yourself

```bash
pip install horus-runtime horus-slurm
git clone https://github.com/temple-compute/pantheon
cd pantheon/workflows/nf-core-ports/w02-rnaseq
```

Point the Slurm targets at your partition and account, then run `workflow.real.yaml` (nf-core default resources) or `workflow.real.rightsized.yaml` (the right-sized configuration from this benchmark). To see what each step used, open the port in [Horus](https://os.templecompute.com/library/nf-core-rnaseq-53d4f3), which charts every task's CPU and memory on every run.

- Horus: [templecompute.com/horus](https://templecompute.com/horus/)
- Engine source: [github.com/temple-compute/horus-runtime](https://github.com/temple-compute/horus-runtime)

## License

The data in this repository is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please cite "Temple Compute, Horus vs Nextflow nf-core/rnaseq benchmark, November 2026".
