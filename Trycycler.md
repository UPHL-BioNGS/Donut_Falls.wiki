# Running Trycycler

WARNING : [Trycycler](https://github.com/rrwick/Trycycler) is not an assembler.

Trycycler divides input fastq files and runs each subset through a variety of assemblers and then attempts to [reconcile](https://github.com/rrwick/Trycycler/wiki/Reconciling-contigs) differences in supposedly similar sequences. For a species of bacteria like _Salmonella enterica_ or _Escherichia coli_ with a genome that is roughly 5M bases, 'Trycycler subsample' generally requires over 10,000 reads. If this threshold is not met, fastq files are instead divided into subsets randomly with [rasusa](https://github.com/mbhall88/rasusa). 

Trycycler will produce a beautiful genome sequence, but has manual steps that can be annoying. Please read the documentation in the [Trycycler wiki](https://github.com/rrwick/Trycycler/wiki) before attempting this workflow.

When Donut Falls fails on the Trycycler reconcile process, there will be a relevant error that must be addressed.

## Sample error:

## Sample error:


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
params.rasusa_options              = '--frac 80'
params.trycycler_subsample_options = ''
params.trycycler_cluster_options   = ''
params.trycycler_consensus_options = ''
params.trycycler_dotplot_options   = ''
params.trycycler_msa_options       = ''
params.trycycler_partition_options = ''
params.trycycler_reconcile_options = ''
```