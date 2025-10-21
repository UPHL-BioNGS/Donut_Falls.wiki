# Preparing input fastq files

Not all reads are usable. 

- Input Nanopore fastq files are filtered with [fastplong](https://github.com/OpenGene/fastplong).
- Input Illumina fastq files are filtered with [fastp](https://github.com/OpenGene/fastp). 
- The filtered Nanopore reads are then subsamples to 150X depth for a typical bacterial genome size with [rasusa](https://github.com/mbhall88/rasusa). 
- No filtering is performed prior to hybrid assembly. 
- Nanopore and Illumina reads are compared with [Mash](https://github.com/marbl/Mash) to provide evidence that the reads are for the same isolate prior to all methods.

```mermaid
---
Donut Falls
---
flowchart LR

A[Nanopore fastq] --> B[fastplong]
B --> C[rasusa]
C --> D[Nanopore assembly]

E[Illumina fastq] --> F[fastp]

F --> G[polishing]
D --> G
E --> H[hybrid assembly]
A --> H
```
