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

Most notable:
- `multiqc/multiqc_report.html` is a report of all samples in the run, their fastp/fastplong, busco, and the bandage graphs.
- `summary/donut_falls_summary.json` is a json file associating all metrics with each sample for a run.
- `summary/donut_falls_summary.tsv` is a tab-delimited file associating all metrics with each sample for a run.
- `$sample/consensus/` is the subdirectory where all consensus files are saved after each step of the workflow.
  - `*reoriented*` are assemblies are reorienting by DNAAPLER but before any polishing
  - `*clair3*` are assemblies after clair3 polishing, but before short-read polishing
  - `*polypolish*` are assemblies after polypolish polishing, but before pypolca polishing
  - `*pypolca*` are assemblies after pypolca polishing
  - `*unicycler*` are hybrid assemblies created by unicycler

<details>

<summary>Full tree of directories</summary>

```
donut_falls_tutorial/
├── multiqc
│   ├── multiqc_data
│   │   ├── busco_plot_bacteria_odb10.txt
│   │   ├── fastp_filtered_reads_plot.txt
│   │   ├── multiqc_busco.txt
│   │   ├── multiqc_citations.txt
│   │   ├── multiqc_data.json
│   │   ├── multiqc_fastp.txt
│   │   ├── multiqc_general_stats.txt
│   │   ├── multiqc.log
│   │   ├── multiqc_software_versions.txt
│   │   └── multiqc_sources.txt
│   └── multiqc_report.html
├── pipeline_info
│   ├── execution_report_2025-06-09_14-21-47.html
│   ├── execution_timeline_2025-06-09_14-21-47.html
│   ├── execution_trace_2025-06-09_14-21-47.txt
│   └── pipeline_dag_2025-06-09_14-21-47.html
├── summary
│   ├── circulocov_summary.txt
│   ├── donut_falls_summary.json
│   ├── donut_falls_summary.tsv
│   ├── flye_summary.tsv
│   ├── gfastats_summary.csv
│   ├── seqkit_summary.tsv
│   ├── software_versions_mqc.yml
│   └── software_versions.yml
└── test
    ├── bandage
    │   ├── bandage_test_mqc.png
    │   ├── test_flye.png
    │   └── test_flye.svg
    ├── busco
    │   ├── test_flye_clair3
    │   │   ├── logs
    │   │   │   ├── bbtools_err.log
    │   │   │   ├── bbtools_out.log
    │   │   │   ├── busco.log
    │   │   │   ├── hmmsearch_err.log
    │   │   │   ├── hmmsearch_out.log
    │   │   │   ├── prodigal_err.log
    │   │   │   └── prodigal_out.log
    │   │   ├── prodigal_output
    │   │   │   └── predicted_genes
    │   │   │       ├── predicted.faa
    │   │   │       ├── predicted.fna
    │   │   │       └── tmp
    │   │   │           ├── prodigal_mode_single_code_11_err.log
    │   │   │           ├── prodigal_mode_single_code_11.faa
    │   │   │           ├── prodigal_mode_single_code_11.fna
    │   │   │           └── prodigal_mode_single_code_11_out.log
    │   │   ├── run_bacteria_odb10
    │   │   │   ├── busco_sequences
    │   │   │   │   ├── fragmented_busco_sequences
    │   │   │   │   ├── multi_copy_busco_sequences
    │   │   │   │   └── single_copy_busco_sequences
    │   │   │   ├── full_table.tsv
    │   │   │   ├── hmmer_output
    │   │   │   │   ├── 1009041at2.out
    │   │   │   │   ├── 1024388at2.out
    │   │   │   │   ├── 1036075at2.out
    │   │   │   │   ├── 1043239at2.out
    │   │   │   │   ├── 1049662at2.out
    │   │   │   │   ├── 1054741at2.out
    │   │   │   │   ├── 1069591at2.out
    │   │   │   │   ├── 1074831at2.out
    │   │   │   │   ├── 1080436at2.out
    │   │   │   │   ├── 1093223at2.out
    │   │   │   │   ├── 1132353at2.out
    │   │   │   │   ├── 1151822at2.out
    │   │   │   │   ├── 1166299at2.out
    │   │   │   │   ├── 1211060at2.out
    │   │   │   │   ├── 1257362at2.out
    │   │   │   │   ├── 1266295at2.out
    │   │   │   │   ├── 1270636at2.out
    │   │   │   │   ├── 1272633at2.out
    │   │   │   │   ├── 1346419at2.out
    │   │   │   │   ├── 1395197at2.out
    │   │   │   │   ├── 1398618at2.out
    │   │   │   │   ├── 1419877at2.out
    │   │   │   │   ├── 143460at2.out
    │   │   │   │   ├── 1456375at2.out
    │   │   │   │   ├── 1470978at2.out
    │   │   │   │   ├── 1490892at2.out
    │   │   │   │   ├── 1491686at2.out
    │   │   │   │   ├── 1497415at2.out
    │   │   │   │   ├── 1502854at2.out
    │   │   │   │   ├── 1504821at2.out
    │   │   │   │   ├── 1505038at2.out
    │   │   │   │   ├── 1540940at2.out
    │   │   │   │   ├── 1567535at2.out
    │   │   │   │   ├── 1572673at2.out
    │   │   │   │   ├── 1574817at2.out
    │   │   │   │   ├── 1590629at2.out
    │   │   │   │   ├── 1592033at2.out
    │   │   │   │   ├── 1595498at2.out
    │   │   │   │   ├── 1623045at2.out
    │   │   │   │   ├── 1661836at2.out
    │   │   │   │   ├── 1666043at2.out
    │   │   │   │   ├── 1671455at2.out
    │   │   │   │   ├── 1674344at2.out
    │   │   │   │   ├── 1676462at2.out
    │   │   │   │   ├── 1692188at2.out
    │   │   │   │   ├── 1698718at2.out
    │   │   │   │   ├── 1701531at2.out
    │   │   │   │   ├── 1702697at2.out
    │   │   │   │   ├── 1707228at2.out
    │   │   │   │   ├── 1713391at2.out
    │   │   │   │   ├── 1720952at2.out
    │   │   │   │   ├── 1758685at2.out
    │   │   │   │   ├── 1760144at2.out
    │   │   │   │   ├── 1766414at2.out
    │   │   │   │   ├── 1772647at2.out
    │   │   │   │   ├── 1776954at2.out
    │   │   │   │   ├── 1786618at2.out
    │   │   │   │   ├── 1799923at2.out
    │   │   │   │   ├── 182107at2.out
    │   │   │   │   ├── 1822215at2.out
    │   │   │   │   ├── 1822695at2.out
    │   │   │   │   ├── 1827295at2.out
    │   │   │   │   ├── 1827334at2.out
    │   │   │   │   ├── 1830156at2.out
    │   │   │   │   ├── 1838961at2.out
    │   │   │   │   ├── 1842956at2.out
    │   │   │   │   ├── 1844275at2.out
    │   │   │   │   ├── 1846503at2.out
    │   │   │   │   ├── 1874945at2.out
    │   │   │   │   ├── 1890943at2.out
    │   │   │   │   ├── 1893906at2.out
    │   │   │   │   ├── 1904463at2.out
    │   │   │   │   ├── 1906715at2.out
    │   │   │   │   ├── 1932144at2.out
    │   │   │   │   ├── 1937072at2.out
    │   │   │   │   ├── 1937493at2.out
    │   │   │   │   ├── 1940575at2.out
    │   │   │   │   ├── 1949059at2.out
    │   │   │   │   ├── 1959318at2.out
    │   │   │   │   ├── 1963491at2.out
    │   │   │   │   ├── 1971380at2.out
    │   │   │   │   ├── 1978865at2.out
    │   │   │   │   ├── 1990141at2.out
    │   │   │   │   ├── 1990650at2.out
    │   │   │   │   ├── 2005443at2.out
    │   │   │   │   ├── 2012682at2.out
    │   │   │   │   ├── 2035880at2.out
    │   │   │   │   ├── 2040741at2.out
    │   │   │   │   ├── 2046660at2.out
    │   │   │   │   ├── 2063644at2.out
    │   │   │   │   ├── 2066663at2.out
    │   │   │   │   ├── 2075502at2.out
    │   │   │   │   ├── 219876at2.out
    │   │   │   │   ├── 223233at2.out
    │   │   │   │   ├── 226836at2.out
    │   │   │   │   ├── 232152at2.out
    │   │   │   │   ├── 26038at2.out
    │   │   │   │   ├── 267682at2.out
    │   │   │   │   ├── 353391at2.out
    │   │   │   │   ├── 384865at2.out
    │   │   │   │   ├── 402899at2.out
    │   │   │   │   ├── 430176at2.out
    │   │   │   │   ├── 4421at2.out
    │   │   │   │   ├── 462069at2.out
    │   │   │   │   ├── 469058at2.out
    │   │   │   │   ├── 504464at2.out
    │   │   │   │   ├── 505485at2.out
    │   │   │   │   ├── 533698at2.out
    │   │   │   │   ├── 662686at2.out
    │   │   │   │   ├── 665824at2.out
    │   │   │   │   ├── 761140at2.out
    │   │   │   │   ├── 776861at2.out
    │   │   │   │   ├── 837522at2.out
    │   │   │   │   ├── 841869at2.out
    │   │   │   │   ├── 874197at2.out
    │   │   │   │   ├── 91428at2.out
    │   │   │   │   ├── 923547at2.out
    │   │   │   │   ├── 932854at2.out
    │   │   │   │   ├── 932993at2.out
    │   │   │   │   ├── 95696at2.out
    │   │   │   │   ├── 9601at2.out
    │   │   │   │   ├── 961486at2.out
    │   │   │   │   ├── 981870at2.out
    │   │   │   │   └── 984717at2.out
    │   │   │   ├── missing_busco_list.tsv
    │   │   │   ├── short_summary.json
    │   │   │   └── short_summary.txt
    │   │   ├── short_summary.specific.bacteria_odb10.test_flye_clair3.json
    │   │   └── short_summary.specific.bacteria_odb10.test_flye_clair3.txt
    │   └── test_flye_reoriented
    │       ├── logs
    │       │   ├── bbtools_err.log
    │       │   ├── bbtools_out.log
    │       │   ├── busco.log
    │       │   ├── hmmsearch_err.log
    │       │   ├── hmmsearch_out.log
    │       │   ├── prodigal_err.log
    │       │   └── prodigal_out.log
    │       ├── prodigal_output
    │       │   └── predicted_genes
    │       │       ├── predicted.faa
    │       │       ├── predicted.fna
    │       │       └── tmp
    │       │           ├── prodigal_mode_single_code_11_err.log
    │       │           ├── prodigal_mode_single_code_11.faa
    │       │           ├── prodigal_mode_single_code_11.fna
    │       │           └── prodigal_mode_single_code_11_out.log
    │       ├── run_bacteria_odb10
    │       │   ├── busco_sequences
    │       │   │   ├── fragmented_busco_sequences
    │       │   │   ├── multi_copy_busco_sequences
    │       │   │   └── single_copy_busco_sequences
    │       │   ├── full_table.tsv
    │       │   ├── hmmer_output
    │       │   │   ├── 1009041at2.out
    │       │   │   ├── 1024388at2.out
    │       │   │   ├── 1036075at2.out
    │       │   │   ├── 1043239at2.out
    │       │   │   ├── 1049662at2.out
    │       │   │   ├── 1054741at2.out
    │       │   │   ├── 1069591at2.out
    │       │   │   ├── 1074831at2.out
    │       │   │   ├── 1080436at2.out
    │       │   │   ├── 1093223at2.out
    │       │   │   ├── 1132353at2.out
    │       │   │   ├── 1151822at2.out
    │       │   │   ├── 1166299at2.out
    │       │   │   ├── 1211060at2.out
    │       │   │   ├── 1257362at2.out
    │       │   │   ├── 1266295at2.out
    │       │   │   ├── 1270636at2.out
    │       │   │   ├── 1272633at2.out
    │       │   │   ├── 1346419at2.out
    │       │   │   ├── 1395197at2.out
    │       │   │   ├── 1398618at2.out
    │       │   │   ├── 1419877at2.out
    │       │   │   ├── 143460at2.out
    │       │   │   ├── 1456375at2.out
    │       │   │   ├── 1470978at2.out
    │       │   │   ├── 1490892at2.out
    │       │   │   ├── 1491686at2.out
    │       │   │   ├── 1497415at2.out
    │       │   │   ├── 1502854at2.out
    │       │   │   ├── 1504821at2.out
    │       │   │   ├── 1505038at2.out
    │       │   │   ├── 1540940at2.out
    │       │   │   ├── 1567535at2.out
    │       │   │   ├── 1572673at2.out
    │       │   │   ├── 1574817at2.out
    │       │   │   ├── 1590629at2.out
    │       │   │   ├── 1592033at2.out
    │       │   │   ├── 1595498at2.out
    │       │   │   ├── 1623045at2.out
    │       │   │   ├── 1661836at2.out
    │       │   │   ├── 1666043at2.out
    │       │   │   ├── 1671455at2.out
    │       │   │   ├── 1674344at2.out
    │       │   │   ├── 1676462at2.out
    │       │   │   ├── 1692188at2.out
    │       │   │   ├── 1698718at2.out
    │       │   │   ├── 1701531at2.out
    │       │   │   ├── 1702697at2.out
    │       │   │   ├── 1707228at2.out
    │       │   │   ├── 1713391at2.out
    │       │   │   ├── 1720952at2.out
    │       │   │   ├── 1758685at2.out
    │       │   │   ├── 1760144at2.out
    │       │   │   ├── 1766414at2.out
    │       │   │   ├── 1772647at2.out
    │       │   │   ├── 1776954at2.out
    │       │   │   ├── 1786618at2.out
    │       │   │   ├── 1799923at2.out
    │       │   │   ├── 182107at2.out
    │       │   │   ├── 1822215at2.out
    │       │   │   ├── 1822695at2.out
    │       │   │   ├── 1827295at2.out
    │       │   │   ├── 1827334at2.out
    │       │   │   ├── 1830156at2.out
    │       │   │   ├── 1838961at2.out
    │       │   │   ├── 1842956at2.out
    │       │   │   ├── 1844275at2.out
    │       │   │   ├── 1846503at2.out
    │       │   │   ├── 1874945at2.out
    │       │   │   ├── 1890943at2.out
    │       │   │   ├── 1893906at2.out
    │       │   │   ├── 1904463at2.out
    │       │   │   ├── 1906715at2.out
    │       │   │   ├── 1932144at2.out
    │       │   │   ├── 1937072at2.out
    │       │   │   ├── 1937493at2.out
    │       │   │   ├── 1940575at2.out
    │       │   │   ├── 1949059at2.out
    │       │   │   ├── 1959318at2.out
    │       │   │   ├── 1963491at2.out
    │       │   │   ├── 1971380at2.out
    │       │   │   ├── 1978865at2.out
    │       │   │   ├── 1990141at2.out
    │       │   │   ├── 1990650at2.out
    │       │   │   ├── 2005443at2.out
    │       │   │   ├── 2012682at2.out
    │       │   │   ├── 2035880at2.out
    │       │   │   ├── 2040741at2.out
    │       │   │   ├── 2046660at2.out
    │       │   │   ├── 2063644at2.out
    │       │   │   ├── 2066663at2.out
    │       │   │   ├── 2075502at2.out
    │       │   │   ├── 219876at2.out
    │       │   │   ├── 223233at2.out
    │       │   │   ├── 226836at2.out
    │       │   │   ├── 232152at2.out
    │       │   │   ├── 26038at2.out
    │       │   │   ├── 267682at2.out
    │       │   │   ├── 353391at2.out
    │       │   │   ├── 384865at2.out
    │       │   │   ├── 402899at2.out
    │       │   │   ├── 430176at2.out
    │       │   │   ├── 4421at2.out
    │       │   │   ├── 462069at2.out
    │       │   │   ├── 469058at2.out
    │       │   │   ├── 504464at2.out
    │       │   │   ├── 505485at2.out
    │       │   │   ├── 533698at2.out
    │       │   │   ├── 662686at2.out
    │       │   │   ├── 665824at2.out
    │       │   │   ├── 761140at2.out
    │       │   │   ├── 776861at2.out
    │       │   │   ├── 837522at2.out
    │       │   │   ├── 841869at2.out
    │       │   │   ├── 874197at2.out
    │       │   │   ├── 91428at2.out
    │       │   │   ├── 923547at2.out
    │       │   │   ├── 932854at2.out
    │       │   │   ├── 932993at2.out
    │       │   │   ├── 95696at2.out
    │       │   │   ├── 9601at2.out
    │       │   │   ├── 961486at2.out
    │       │   │   ├── 981870at2.out
    │       │   │   └── 984717at2.out
    │       │   ├── missing_busco_list.tsv
    │       │   ├── short_summary.json
    │       │   └── short_summary.txt
    │       ├── short_summary.specific.bacteria_odb10.test_flye_reoriented.json
    │       └── short_summary.specific.bacteria_odb10.test_flye_reoriented.txt
    ├── circulocov
    │   └── test_flye_reoriented
    │       ├── cov.txt
    │       ├── depth.txt
    │       ├── fastq
    │       │   ├── test_flye_reoriented_edge_1_nanopore.fastq.gz
    │       │   └── test_flye_reoriented_unmapped_nanopore.fastq.gz
    │       ├── nanopore_cov.txt
    │       ├── nanopore_full_depth.txt
    │       ├── nanopore_window_depth.txt
    │       ├── overall_summary.txt
    │       ├── test_flye_reoriented_edge_1.png
    │       ├── test_flye_reoriented.map-ont.bam
    │       └── test_flye_reoriented.map-ont.bam.bai
    ├── clair3
    │   ├── log
    │   │   ├── 1_call_var_bam_pileup.log
    │   │   └── parallel_1_call_var_bam_pileup.log
    │   ├── merge_output.vcf.gz
    │   ├── pileup.vcf.gz
    │   ├── pileup.vcf.gz.tbi
    │   ├── run_clair3.log
    │   ├── test
    │   ├── test_flye_clair3.fasta
    │   └── tmp
    │       ├── CHUNK_LIST
    │       ├── CMD
    │       ├── CONTIGS
    │       ├── full_alignment_output
    │       │   └── candidate_bed
    │       ├── gvcf_tmp_output
    │       ├── merge_output
    │       ├── phase_output
    │       │   ├── phase_bam
    │       │   └── phase_vcf
    │       └── pileup_output
    │           └── pileup_edge_1_1.vcf
    ├── consensus
    │   ├── sub_test_flye_clair3.fasta
    │   ├── sub_test_flye_reoriented.fasta
    │   ├── test_flye_clair3.fasta
    │   └── test_flye_reoriented.fasta
    ├── dnaapler
    │   ├── dnaapler_1749501740.6743014.log
    │   ├── logs
    │   │   ├── mmseqs easy-search_427a753ad63c9425531a9fbe40e40b976ca5379bf68908a1c3e8ac78a4cdc338.err
    │   │   └── mmseqs easy-search_427a753ad63c9425531a9fbe40e40b976ca5379bf68908a1c3e8ac78a4cdc338.out
    │   ├── test_flye_all_reorientation_summary.tsv
    │   ├── test_flye_MMseqs2_output.txt
    │   └── test_flye_reoriented.fasta
    ├── fastplong
    │   ├── test_fastplong.fastq.gz
    │   ├── test_fastplong.html
    │   └── test_fastplong.json
    ├── flye
    │   ├── 00-assembly
    │   │   ├── draft_assembly.fasta
    │   │   └── draft_assembly.fasta.fai
    │   ├── 10-consensus
    │   │   ├── consensus.fasta
    │   │   ├── minimap.bam.csi
    │   │   └── minimap.stderr
    │   ├── 20-repeat
    │   │   ├── graph_after_rr.gv
    │   │   ├── graph_before_rr.fasta
    │   │   ├── graph_before_rr.gfa
    │   │   ├── graph_before_rr.gv
    │   │   ├── read_alignment_dump
    │   │   ├── repeat_graph_dump
    │   │   └── repeat_graph_edges.fasta
    │   ├── 30-contigger
    │   │   ├── contigs.fasta
    │   │   ├── contigs.fasta.fai
    │   │   ├── contigs_stats.txt
    │   │   ├── graph_final.fasta
    │   │   ├── graph_final.gfa
    │   │   ├── graph_final.gv
    │   │   └── scaffolds_links.txt
    │   ├── 40-polishing
    │   │   ├── base_coverage.bed.gz
    │   │   ├── contigs_stats.txt
    │   │   ├── edges_aln.bam.csi
    │   │   ├── filtered_contigs.fasta
    │   │   ├── filtered_contigs.fasta.fai
    │   │   ├── filtered_stats.txt
    │   │   ├── minimap_1.bam.csi
    │   │   ├── minimap.stderr
    │   │   └── polished_edges.gfa
    │   ├── assembly.fasta
    │   ├── assembly_graph.gfa
    │   ├── assembly_graph.gv
    │   ├── assembly_info.txt
    │   ├── flye.log
    │   ├── params.json
    │   ├── test_assembly_info.tsv
    │   ├── test_flye.fasta
    │   └── test_flye.gfa
    ├── gfastats
    │   ├── test_flye_gfastats_summary.csv
    │   └── test_flye_gfastats.txt
    ├── rasusa
    │   └── test_rasusa.fastq.gz
    └── seqkit
        └── test_seqkit_stats.tsv

57 directories, 388 files
```
</details>


### Step 5. Test other parameters 

This dataset is good enough to test other parameters. Try adjusting the assembler.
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