# Assembly subworkflow

Nanopore fastq files are assembled in two major ways : 
- nanopore-first/nanopore-only
- hybrid assembly

## Nanopore-only assembly (recommended)

The basic workflow is to take [fastplong](https://github.com/OpenGene/fastplong/issues)-filtered Nanopore reads, assemble them, put together some assembly metrics through custom scripts, and rotate the closed sequences with [dnaapler](https://sanger-pathogens.github.io/circlator/).

There are several assemblers included in Donut Falls
- [flye](https://github.com/fenderglass/Flye) (params.assembler = 'flye')
- [myloasm](https://github.com/bluenote-1577/myloasm) (params.assembler = 'myloasm')
- [raven](https://github.com/lbcb-sci/raven) (params.assembler = 'raven')

```mermaid
---
Donut Falls
---
flowchart TD

A[filtered fastq] --> B[assembly with flye, myloasm, or raven]
B --> C[custom scripts for assembly information]
C --> G[seqkit sort to order fasta]
G --> D[dnaapler]
D --> E[consensus fasta]
```

## Hybrid Assembly with Unicycler

- [Unicycler](https://github.com/rrwick/Unicycler) (params.assembler = 'unicycler')

Unicycler hybrid assembly is an option if both Illumina and Nanopore reads are present. Unicycler will align reads with spades, use the long-reads to link the contigs, rotate the assemblies, and perform polishing.

```mermaid
---
Donut Falls
---
flowchart TD

A[filtered fastq] --> B[assembly with unicycler]
B --> C[custom scripts for assembly information]
C --> E[consensus fasta]
```


## Custom scripts

The custom processes of `flye_header`, `gfa_to_fasta`, `unicycler_info`, and `myloasm_info` are specific for flye, raven, unicycler, and myloasm respectively. Notable, these processes convert gfa files to fasta files, adjust the headers of fasta files to include relevant information, and create the `*assembly_info.txt` used for the summary file. They should not impact the circularity or sequence in any way. The original, raw fasta and gfa files are found in `${params.outdir}/${meta.id}/${assembler}` for comparison or use.