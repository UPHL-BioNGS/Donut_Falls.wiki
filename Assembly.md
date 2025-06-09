# Assembly subworkflow

Nanopore fastq files are assembled in two major ways : nanopore-first/nanopore-only or with hybrid assembly.

## Nanopore-only assembly (recommended)

The basic workflow is to take [fastplong](https://github.com/OpenGene/fastplong/issues)-filtered Nanopore reads, assemble them, evaluate draft genomes with [gfastats](https://github.com/vgl-hub/gfastats), and rotate the closed sequences with [dnaapler](https://sanger-pathogens.github.io/circlator/).

There are several assemblers included in Donut Falls
- [flye](https://github.com/fenderglass/Flye) (params.assembler = 'flye')
- [raven](https://github.com/lbcb-sci/raven) (params.assembler = 'raven')

```mermaid
---
Donut Falls
---
flowchart TD

A[filtered fastq] --> B[assembly with flye or raven]
B --> C[gfastats]
C --> F[gfa_to_fasta]
F --> G[seqkit sort to order fasta]
G --> D[dnaapler]
D --> E[consensus fasta]
```

Of note, there is a custom `gfa_to_fasta` process that converts gfa files into fasta files for following steps as opposed to generated fasta files due to how different assemblers function. This is likely due to legacy reasons when the goal was to allow the use of any long-read assembler.

## Hybrid Assembly with Unicycler

- [Unicycler](https://github.com/rrwick/Unicycler) (params.assembler = 'unicycler')

Unicycler hybrid assembly is an option if both Illumina and Nanopore reads are present. Unicycler will align reads with spades, use the long-reads to link the contigs, rotate the assemblies, and perform polishing. 