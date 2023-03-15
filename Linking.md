# linking

This wiki page is dedicated to all the developers who prefer not to re-invent the wheel. You are our people.

Nextflow has the capacity to link workflows to workflows to workflows to modules. It's a beautiful thing and more information is available on this concept in the [nextflow documentation](https://www.nextflow.io/docs/edge/dsl2.html#module-inclusion).

Not all nextflow workflows can be linked together, however, mostly due to essential scripts in 'bin'. There has been an effort made to make Donut Falls "linkable", mainly because WE wanted to link this workflow to another workflow.

## Parameters
Donut Falls does have a lot of parameters. If run via subworkflow, these must be passed to the subworkflow or 'null' values will appear in the commands and cause processes to fail. A list of parameters and their default values can be found in the schema file at [Donut_Falls/nextflow_schema.json](https://github.com/UPHL-BioNGS/Donut_Falls/blob/main/nextflow_schema.json).

## Input channels:

- ch_input_files = tuple(sample, nanopore fastq, [illumina R1, illumina R2])
  - note : if there are no Illumina fastq files, the tuple should be tuple(sample, nanopore fastq, null)
- ch_remove = optional file for Trycycler to remove sequences from reconcile
- ch_sequencing_summary = optional file of the sequencing summary file from the nanopore sequencing run

## Emit channels
If you need additional channels, please [submit an issue](https://github.com/UPHL-BioNGS/Donut_Falls/issues)

- ch_filtered_nanopore = tuple(sample, nanopore reads that have been through porechop and filtlong)
- ch_filtered_illumina = tuple(sample, illumina reads that have been through fastp)
- ch_assembled_genome = tuple(sample, generated consensus fasta file after medaka polishing for nanopore-only or after polca polishing for nanopore-with-illumina-reads or the consensus generated from hybrid assembly)
- ch_all_consensus = tuple(sample, [generated consensus fasta files including for each stage of polishing])

## Basic usage
Below is a pseudo code example of how to to include Donut Falls in another Nextflow workflow

```nextflow
include { donut_falls } from "<path to donut falls root directory>" addParams(<add relevant parameters>)
include { other_workflow_or_module } from "<path to other_workflow_or_module>"

Channel
 .<get input>
 .<manipulate input to create tuple(sample, nanopore fastq, null)>
 .set(ch_input_for_donut_falls)

workflow {
 donut_falls(ch_input_for_donut_falls)
 other_workflow_or_module(donut_falls.out.ch_assembled_genome)
}
```


```
