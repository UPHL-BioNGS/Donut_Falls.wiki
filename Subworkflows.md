# Subworkflows

Donut Falls is divided into several sub-workflows
- [filter](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/Filter)
- [assembly](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/Assembly)
- [polish](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/polish)
- [hybrid](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/hybrid)
- [metrics](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/metrics)
- [test](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/test)
- [trycycler](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/Trycycler)


## Basic connection of subworkflows

```mermaid
flowchart TB
    subgraph Nanopore assembly
    A[nanopore fastq]-->B[filter]
    B --> C[assembly with assembler]
    C --> D[polishing with medaka]
    end
    subgraph With Illumina polishing
    F[illumina fastq] --> B
    D --> G[polypolish]
    F --> G
    G --> H[polca]
    end

    subgraph Hybrid assembly
    H[illumina fastq] --> I[assembly]
    J[nanopore fastq] --> I
    end

    A --> E[metrics]
    C --> E
    D --> E
    G --> E
    I --> E
```