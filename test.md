# test subworkflow

The test subworkflow downloads some reads from zenodo to use in the workflow. 

## Tutorial

This suboworkflow, thereby, can also be used for a tutorial

### Step 1. Get the relevant file

```bash
wget https://zenodo.org/records/10779911/files/df_test_files.tar.gz
tar -xvf df_test_files.tar.gz
```

There should now be a directory `test_files` in your current directory with three fastq files inside of it

```bash
$ ls test_files/
test_illumina_1.fastq.gz  test_illumina_2.fastq.gz  test_nanopore.fastq.gz
```

- test_nanopore.fastq.gz : some Nanopore reads for a Salmonella plasmid
- test_illumina_{1,2}.fastq.gz : some corresponding Illumina paired-end reads


Of note, Illumina reads are optional in the workflow, but are required for Unicycler assembly and polypolish/pypolca polishing.

### Step 2. Create sample sheet

```bash
echo "sample,fastq" > sample_sheet.csv
echo "test,test_files/test_nanopore.fastq.gz" >> sample_sheet.csv
```

### Step 3. Run the workflow with default parameters
```bash
nextflow run UPHL-BioNGS/Donut_Falls -profile docker --sample_sheet sample_sheet.csv --outdir donut_falls_tutorial
```

The output looks something like the following
```
$ nextflow run UPHL-BioNGS/Donut_Falls -profile docker --sample_sheet sample_sheet.csv --outdir donut_falls_tutorial

 N E X T F L O W   ~  version 25.04.1

Launching `https://github.com/UPHL-BioNGS/Donut_Falls` [agitated_miescher] DSL2 - revision: 561d5257ba [main]

 __                    ___          
|  ) _   _      _)_    )_ _   ) ) _ 
|_/ (_) ) ) (_( (_    (  (_( ( ( (  
                                 _) 
Currently using the Donut Falls workflow for use with nanopore sequencing
Author: Erin Young
email: eriny@utah.gov
Version: 1.16.25150
executor >  local (4)
[-        ] process > DONUT_FALLS:mash             -
[34/47bb2b] process > DONUT_FALLS:seqkit (test)    [100%] 1 of 1 ✔
[-        ] process > DONUT_FALLS:fastp            -
[9c/8a7ae3] process > DONUT_FALLS:fastplong (test) [100%] 1 of 1 ✔
[8e/bc1729] process > DONUT_FALLS:rasusa (test)    [100%] 1 of 1 ✔
[32/927997] process > DONUT_FALLS:flye (test)      [  0%] 0 of 1
[-        ] process > DONUT_FALLS:bandage          -
[-        ] process > DONUT_FALLS:gfastats         -
[-        ] process > DONUT_FALLS:gfa_to_fasta     -
[-        ] process > DONUT_FALLS:sort             -
[-        ] process > DONUT_FALLS:dnaapler         -
[-        ] process > DONUT_FALLS:circulocov       -
[-        ] process > DONUT_FALLS:clair3           -
[-        ] process > DONUT_FALLS:bcftools         -
[-        ] process > DONUT_FALLS:bwa              -
[-        ] process > DONUT_FALLS:polypolish       -
[-        ] process > DONUT_FALLS:pypolca          -
[-        ] process > DONUT_FALLS:busco            -
[-        ] process > DONUT_FALLS:png              -
[-        ] process > DONUT_FALLS:versions         -
[-        ] process > DONUT_FALLS:summary          -
[-        ] process > DONUT_FALLS:multiqc          -
[-        ] process > DONUT_FALLS:copy             -
```


### Step 4. Wait until completed

Final results will be in donut_falls_tutorial

### Step 5. Test other parameters 

This dataset is generally good enough to test other parameters. Try adjusting the assembler.
```bash
nextflow run UPHL-BioNGS/Donut_Falls -profile singularity --sample_sheet sample_sheet.csv --outdir donut_falls_tutorial_raven --assembler raven
```

Or using the Illumina reads with a new sample sheet

```bash
echo "sample,fastq,fastq_1,fastq_2" > sample_sheet_hybrid.csv
echo "test,test_files/test_nanopore.fastq.gz,test_files/test_illumina_1.fastq.gz,test_files/test_illumina_2.fastq.gz" >> sample_sheet_hybrid.csv
```

This allows hybrid assembly with unicycler and short-read polishing with polypolish and pypolca.

```bash
nextflow run UPHL-BioNGS/Donut_Falls -profile singularity --sample_sheet sample_sheet.csv --outdir donut_falls_tutorial_raven --assembler unicycler,flye
```


## Test profile

There is also a test profile that can be run
```bash
nextflow run UPHL-BioNGS/Donut_Falls -profile docker,test --outdir testing
```