# Evaluating results

TBD

Basically:
Nanopore reads map to assembly
Nanopore reads are long and high quality
Illumina reads map to assembly
Illumina reads pair correctly and don't get filtered out
Even coverage for each piece of the genome
Things are circular
Busco C is 100

## Quality Metrics

Donut Falls is meant to be a simple workflow, so there are not a lot of extra tools outside of polishing an assembly. There are some tools that are used to assess the quality of an assembly. These metrics are discussed [elsewhere](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/evaluation#evaluating-results) in this wiki.

```mermaid
flowchart TD

B[gfa files] --> E[bandage for assembly visualization]
C[input fastq files] --> F[seqkit for stats]
A --> G[circulocov for coverage information]
A[assembly fasta files] --> D[busco]
C --> G
E --> T[multiqc report]
D --> T
