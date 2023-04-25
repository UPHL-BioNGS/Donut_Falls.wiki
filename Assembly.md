# Assembly subworkflow

The basic workflow is to take the filtered Nanopore reads, assemble them, evaluate draft genomes with [gfastats](https://github.com/vgl-hub/gfastats), and rotate the closed sequences with [circlator](https://sanger-pathogens.github.io/circlator/).

There are several assemblers included in Donut Falls
- [flye](https://github.com/fenderglass/Flye)       (params.assembler = 'flye')
- [raven](https://github.com/lbcb-sci/raven)        (params.assembler = 'raven')
- [miniasm and minipolish](https://github.com/rrwick/Minipolish) (params.assembler = 'miniasm')
- [unicycler](https://github.com/rrwick/Unicycler) (params.assembler = 'lr_unicycler')

```mermaid
---
Donut Falls
---
flowchart LR

A[filtered fastq] --> B[assembly]
B --> C[gfastats]
B --> F[Bandage]
C --> D[circlator]
D --> E[consensus fasta]
```

Relevant parameters (params) and their default values
```
params.assembler          = 'flye' // or 'raven' or 'miniasm' or 'lr_unicycler' or 'dragonflye'
params.bandage_options    = ''
params.circlator_options  = ''
params.dragonflye_options = ''
params.flye_options       = ''
params.gfastats_options   = ''
params.raven_options      = '--polishing-rounds 2'
params.unicycler_options  = ''
```