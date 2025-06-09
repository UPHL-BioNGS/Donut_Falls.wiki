# Polishing

Polishing nanopore reads is the process of taking draft genomes and improving them through additional comparisons of the draft genomes with the relevant reads. It is recommended to polish assemblies due to the higher error rates in Nanopore reads. This workflow only uses one round of polish for each of these tools. If there is a need for additional rounds of polishing, linking this workflow to another nextflow workflow is an option and instructions for doing so are covered in the [linking workflows wiki page](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/Linking).

Donut Falls is a conservative workflow in that there are only three polishers that each are run once:
- [clair3](https://github.com/HKU-BAL/Clair3) is a nanopore-only polisher
  - Nanopore reads are mapped onto the assembly with [minimap2](https://github.com/lh3/minimap2) as part of [circulocov](https://github.com/erinyoung/CirculoCov) prior to [clair3](https://github.com/HKU-BAL/Clair3)
  - Variants identified via clair3 are incorporated into the assembly with [bcftools](https://samtools.github.io/bcftools/bcftools.html) 
- [Polypolish](https://github.com/rrwick/Polypolish) makes changes according to mapped reads.
  - Illumina reads are mapped onto the assembly with [bwa](https://github.com/lh3/bwa) prior to [polypolish](https://github.com/rrwick/Polypolish)
- [pypolca](https://github.com/gbouras13/pypolca) makes changes according to mapped reads

Both [polypolish](https://github.com/rrwick/Polypolish) and [pypolca](https://github.com/gbouras13/pypolca) require the input of Illumina reads.

All draft genomes in their varying states of polishing are sent to [busco](https://gitlab.com/ezlab/busco) for comparison.

Hybrid assembly does not use the polishing subworkflow.


```mermaid
---
Donut Falls
---
flowchart LR

A[assembled genome] --> B[circulocov for minimap2 assembly]
B --> C[clair3]
C --> D[bcftools for incorporation]
D --> E[bwa]
E --> F[polypolish]
F --> G[pypolca]
G --> H[consensus fasta]
I[illumina fastq] --> E
I --> G
```
