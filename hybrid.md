# hybrid assembly subworkflow

Hybrid assembly using Illumina and Nanopore reads remains widely popular. 

There are several hybrid assemblers included in this workflow that must be specified with 'params.assembler'
- [unicycler](https://github.com/rrwick/Unicycler) (params.assembler = 'unicycler')
- [masurca](https://github.com/alekseyzimin/masurca) (params.assembler = 'masurca')

This subworkflow is fairly straightforward because these assemblers perform QC on both the Illumina and Nanopore reads.

```mermaid
---
Donut Falls
---
flowchart LR

A[nanopore fastq] --> B[hybrid assembly]
C[illumina fastq] --> B
B --> E[consensus fasta]
B --> F[Bandage]
```

Relevant parameters (params) and their default values
```
params.assembler                   = 'unicycler' // or 'masurca'
params.bandage_options             = ''
params.masurca_options             = ''
params.unicycler_options           = ''
```