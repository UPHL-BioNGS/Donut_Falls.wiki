# polishing subworkflow

Polishing nanopore reads is the process of taking draft genomes and improving them through additional comparisons of the draft genomes with the relevant reads. [Medaka](https://github.com/nanoporetech/medaka) uses nanopore reads to improve the draft genome. [Polypolish](https://github.com/rrwick/Polypolish) and [POLCA](https://github.com/alekseyzimin/masurca#polca) use Illumina reads. This workflow only uses one round of polish for each of these tools due to the increase in quality of nanopore reads. If there is a need for additional rounds of polishing, linking this workflow to another nextflow workflow is an option and instructions for doing so are covered in the [linking workflows wiki page](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/Linking).

All draft genomes in their varying states of polishing are sent to [busco](https://gitlab.com/ezlab/busco) in the [metrics subworkflow](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/metrics) for comparison.

Hybrid assembly does not use the polishing subworkflow.


```mermaid
---
Donut Falls
---
flowchart LR

A[assembled genome] --> B[medaka]
B --> C[polypolish]
C --> F[bwa]
F --> D[polca]
D --> E[consensus fasta]
G[illumina fastq] --> C
G --> F
```

Relevant parameters (params) and their default values
```
params.medaka_options              = ''
params.polca_options               = ''
params.polypolish_options          = ''
```