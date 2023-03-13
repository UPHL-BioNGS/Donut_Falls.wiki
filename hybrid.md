# hybrid assembly subworkflow

# filter subworkflow

Basecalled Nanopore sequencing reads can have varying levels of quality. As such, Nanopore fastq files are run through [porechop](https://github.com/rrwick/Porechop) to remove any remaining barcodes and adapter sequences and [filtlong](https://github.com/rrwick/Filtlong) to reduce the sample set to the highest subset of reads.

```mermaid
---
Donut Falls
---
flowchart LR

A[filtered fastq] --> B[assembly]
B --> C[gfastats]
C --> D[circlator]
D --> E[consensus fasta]
```

Relevant parameters (params) and their default values
```
params.busco_options               = ''
params.circlator_options           = ''
params.fastp_options               = ''
params.filtlong_options            = '--min_length 1000 --keep_percent 95'
params.flye_options                = ''
params.gfastats_options            = ''
params.masurca_options             = ''
params.medaka_options              = ''
params.multiqc_options             = ''
params.nanoplot_summary_options    = ''
params.nanoplot_options            = ''
params.polca_options               = ''
params.polypolish_options          = ''
params.porechop_options            = ''
params.quast_options               = ''
params.rasusa_options              = '--frac 80'
params.raven_options               = '--polishing-rounds 2'
params.trycycler_subsample_options = ''
params.trycycler_cluster_options   = ''
params.trycycler_consensus_options = ''
params.trycycler_dotplot_options   = ''
params.trycycler_msa_options       = ''
params.trycycler_partition_options = ''
params.trycycler_reconcile_options = ''
params.unicycler_options           = ''
```