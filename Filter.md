# filter subworkflow

Basecalled Nanopore sequencing reads can have varying levels of quality. As such, Nanopore fastq files are run through [porechop](https://github.com/rrwick/Porechop) to remove any remaining barcodes and adapter sequences and [filtlong](https://github.com/rrwick/Filtlong) to reduce the sample set to the highest quality subset of reads. Illumina fastq files are run through [fastp](https://github.com/OpenGene/fastp) to remove poor quality reads. PHIX removal is not part of this workflow.

```mermaid
---
Donut Falls
---
flowchart LR

A[nanopore fastq] --> B[porechop]
B --> C[filtlong]
C --> H[gzip compression]
H --> D[filtered nanopore reads]
F[illumina fastq] --> G[fastp] 
G --> E[filtered illumina reads]
```

Relevant parameters (params) and their default values
```
params.fastp_options               = ''
params.filtlong_options            = '--min_length 1000 --keep_percent 95'
params.porechop_options            = ''
```