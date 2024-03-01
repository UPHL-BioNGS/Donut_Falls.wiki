# Frequently asked questions

## What do I do if I encounter an error?

**TELL US ABOUT IT!!!**
* [Github issue](https://github.com/UPHL-BioNGS/Donut_Falls/issues)
* Send us a message on slack

Be sure to include the command used, what config file was used, and what the **nextflow** error was. 

## Do you have some recommended light reading for assembly rationale?

Dr. Wick has a wonderful tutorial available at https://github.com/rrwick/Perfect-bacterial-genome-tutorial

## Which assembler is best?
We are flattered that there are those out there that think we can summarize a response into something that would fit into a github readme. In summary, the three aligners do different things and have different issues. The default is flye due to its popularity.

When comparing four samples that went through 'flye', 'minasm', and 'raven' assembly via visualizing their gfa files in bandage, these assemblies look very similar. There are instances, however, where the genome is closed from one assembler but could not be circularized in another. Sometimes there are different numbers of plasmids as well. 

| | flye | miniasm and minipolish | raven |
|:-------------------------:|:-------------------------:|:-------------------------:|:-------------------------:|
| sample 1 | <img width="1604" src="https://github.com/UPHL-BioNGS/Donut_Falls/blob/3b6c500545e29ffd083ebf4fca052384619dabbe/images/flye_2735071.png"> | <img width="1604" src="https://github.com/UPHL-BioNGS/Donut_Falls/blob/3b6c500545e29ffd083ebf4fca052384619dabbe/images/miniasm_2735071.png"> | <img width="1604" src="https://github.com/UPHL-BioNGS/Donut_Falls/blob/3b6c500545e29ffd083ebf4fca052384619dabbe/images/raven_2735071.png"> |
| sample 2 | <img width="1604" src="https://github.com/UPHL-BioNGS/Donut_Falls/blob/3b6c500545e29ffd083ebf4fca052384619dabbe/images/flye_2953647.png"> | <img width="1604" src="https://github.com/UPHL-BioNGS/Donut_Falls/blob/3b6c500545e29ffd083ebf4fca052384619dabbe/images/miniasm_2953647.png"> | <img width="1604" src="https://github.com/UPHL-BioNGS/Donut_Falls/blob/3b6c500545e29ffd083ebf4fca052384619dabbe/images/raven_2953647.png"> |
| sample 3 | <img width="1604" src="https://github.com/UPHL-BioNGS/Donut_Falls/blob/3b6c500545e29ffd083ebf4fca052384619dabbe/images/flye_3302496.png"> | <img width="1604" src="https://github.com/UPHL-BioNGS/Donut_Falls/blob/3b6c500545e29ffd083ebf4fca052384619dabbe/images/miniasm_3302496.png"> | <img width="1604" src="https://github.com/UPHL-BioNGS/Donut_Falls/blob/3b6c500545e29ffd083ebf4fca052384619dabbe/images/raven_3302496.png"> |
| sample 4 | <img width="1604" src="https://github.com/UPHL-BioNGS/Donut_Falls/blob/3b6c500545e29ffd083ebf4fca052384619dabbe/images/flye_3313737.png"> | <img width="1604" src="https://github.com/UPHL-BioNGS/Donut_Falls/blob/3b6c500545e29ffd083ebf4fca052384619dabbe/images/miniasm_3313737.png"> | <img width="1604" src="https://github.com/UPHL-BioNGS/Donut_Falls/blob/3b6c500545e29ffd083ebf4fca052384619dabbe/images/raven_3313737.png"> |

If perfection is the goal, please try [Trycycler](https://github.com/rrwick/Trycycler), which is covered on the [trycycler wiki page](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/Trycycler).

Trycycler is a useful tool that reconciles generated consensus sequences from other assemblers, but has manual steps. There was an attempt to automate these steps into this workflow, but the assemblies did not achieve the desired quality. Other devs more talented that we are may have solved the issues that we were experiencing.

## Is there anything for quality evalution?
In general, longer reads are better.

Currently the brunt of QC is being undertaken by [NanoPlot](https://github.com/wdecoster/NanoPlot), [busco](https://gitlab.com/ezlab/busco), and [circulocov](https://github.com/erinyoung/CirculoCov)

### Nanoplot graph of pore health

The greener the better. This is from using the optional sequencing_summary param (params.sequencing_summary = "nanopore sequencing summary file").

<img src="https://github.com/UPHL-BioNGS/Donut_Falls/blob/3b6c500545e29ffd083ebf4fca052384619dabbe/images/barcode01_ActivityMap_ReadsPerChannel.png" width="600" />

### Nanopore read quality

Samples with "few" or "short" reads likely need a different workflow. All reads with lengths less than 1000 are discarded.

<img width="600" src="https://github.com/UPHL-BioNGS/Donut_Falls/blob/3b6c500545e29ffd083ebf4fca052384619dabbe/images/ONT_LVQ.png">

### Circulocov Read Depth

Contigs with few reads mapping to them should be discarded.

![2735071_flye_reoriented_edge_1](https://github.com/UPHL-BioNGS/Donut_Falls/assets/28793649/c5f748db-a751-4906-8e9c-3da806736213)


## Where is an example config file?
To get a copy of the [template file](.configs/donut_falls_template.config) that Donut Falls uses by default, run 
```
nextflow run UPHL-BioNGS/Donut_Falls --config_file true
```
This creates an `edit_me.config` file in the current directory that the **End User** can edit for their own purpose. This file can be renamed with no penalty.

To use this edited config file, simply use `-c` on the command line.

```
nextflow run UPHL-BioNGS/Donut_Falls -r main -profile singularity --reads reads -c edit_me.config
```

## Why does flye keep failing?
Most of this has to do with the quality of the nanpore reads and flye's internal workings. Right now, flye errors are set to be ignored by default, but this can be adjusted in a config file. A common error and ways around it are found in [this issue thread](https://github.com/fenderglass/Flye/issues/128). This means that the **End User** will need a config file with the specified flye parameters.

Some example lines for a config file
```
process {
    withName: flye {
        ext.args = "--asm-coverage 50"
    }
}
```
Or something like this
```
process {
    withName: flye {
        ext.args = "--meta"
    }
}
```


## How were flye, raven, and unicycler chosen for this workflow?
They perform _well_. 

We did attempt adding [canu](https://github.com/marbl/canu), but the assembly took forever. 

We used to include [dragonflye](https://github.com/rpetit3/dragonflye) to this workflow, but this assembler was dropped because versions later than 1.0.14 stopped working on our system.

We would like to include [plassembler](https://github.com/gbouras13/plassembler) or [hybracter](https://github.com/gbouras13/hybracter) as options, but the documentation for these requires more effort than we can put in at the moment.

Note: both dragonflye and hybracter already perform many of the steps of Donut Falls and End Users may want to use those tools instead.

If the **End User** prefers other assemblers, please let me know and we'll work in some options. 

**Warning** : If there's not a relaible container of the suggested tool, we'll request the **End User** create a container for that tool and contribute to [StaPH-B's docker repositories](https://github.com/StaPH-B/docker-builds).

## Why was pilon or "insert name of other polisher" not included?
Polishing can be tricky in that there is an intention to remove errors from nanopore sequencing, but then not force the introduction of new errors. As such, a minimum amount of polishing exists in this workflow. If there is a desire to add additional polishers or more rounds of polishing, please read about linking to another nextflow workflow which is covered on a different [wiki page](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/Linking).

## What if I'm starting with fast5 files?
Then the **End User** needs to do basecalling and demultiplexing with [guppy](https://nanoporetech.com/nanopore-sequencing-data-analysis) first. 

Something like the following to get the fastq files.
```
# With config file
guppy_basecaller -i <input path> -s <save path> -c <config file> [options]
# With flowcell and kit name
guppy_basecaller -i <input path> -s <save path> --flowcell <flowcell name> --kit <kit name>
```

Something like the following to get the demultiplexed fastq files.
```
guppy_barcoder -i <input fastq path> -s <save path> --barcode_kits <kit name>
```

Linking a nextflow workflow to Donut Falls is discussed in a [separate wiki page](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/Linking) if there is a desire to create a nextflow basecalling workflow that uses Donut Falls for assembly.