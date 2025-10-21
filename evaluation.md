# Evaluating results

There are several processes in Donut Falls meant to provide insight on the quality of the input files and resultant assemblies.

- [Bandage](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/evaluation#bandage)
- [Busco](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/evaluation#busco)
- [CirculoCov](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/evaluation#circulocov)
- [Dnaapler](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/evaluation#dnaapler)
- [fastp/fastplong](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/evaluation#fastpfastplong)
- [flye](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/evaluation#flye)
- [gfastats](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/evaluation#gfastats) (only used for raven assemblies)
- [Mash](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/evaluation#mash)
- [SeqKit](https://github.com/UPHL-BioNGS/Donut_Falls/wiki/evaluation#seqkit)


```mermaid
flowchart LR

B[gfa files] --> E[bandage for assembly visualization]
B --> W[gfa stats for stats on circularization and basic metrics]
C[input fastq files] --> F[seqkit for basic metrics of fastq files]
C --> U[mash for distance calculation]
C --> V[fastplong and fastp for filtering]
A --> G[circulocov for coverage information]
A[assembly fasta files] --> D[busco for core gene evaluation]
C --> G
E --> T[multiqc report]
D --> T
V --> T
```

## Bandage

[Bandage](https://github.com/rrwick/Bandage) graphs are visualizations of the gfa files produced by assemblers. 

These images are found in `${params.outdir}/${sample}/bandage` as well as in the multiqc report.

### Good

![3624645_flye](https://github.com/user-attachments/assets/ab7f9c19-0c29-4608-b8fa-1527c17f166c)

This is a bandage graph of an isolate with a closed circular chromosome and two closed plasmids.

### Not-as-good

![3626475_flye](https://github.com/user-attachments/assets/9f00dd6e-338d-4c0f-9d82-9594de16e2a6)

This is a bandage graph of an incomplete assembly.

## Busco

Benchmarking Universal Single-Copy Orthologs (BUSCO) are genes supposedly in every organism. [Busco](https://gitlab.com/ezlab/busco) looks for these using the `bacteria_odb` dataset for each assembly at each step in the workflow. BUSCOs are present as Complete (C) Single (S) copies, Complete Duplicate (D) copies, Fragmented (F), or Missing (M).

These results are found in `${params.outdir}/${sample}/busco`, the donut falls summary files `${params.outdir}/summary/donut_falls.{json,tsv}`, and the multiqc report.

### Good

Good results with busco include a high percentage of complete

<img width="1400" alt="Screenshot 2025-06-09 at 3 56 50 PM" src="https://github.com/user-attachments/assets/ed8be0ee-8ae7-4624-b5d5-ff596f7c3a89" />

In the multiQC report, the BUSCOs are mostly complete and single-copy.

In the string `"busco": "C:98.4%[S:98.4%,D:0.0%],F:0.0%,M:1.6%,n:124",`, the identified BUSCOs were 98.4% complete with all of those being singletons and no duplicates, no fragmented BUSCOs were identified, and 1.6% of BUSCOs were missing out of 124 BUSCOs in the database.

### Not-as-good

<img width="1226" alt="Screenshot 2025-06-09 at 3 55 20 PM" src="https://github.com/user-attachments/assets/10d0e791-235b-4245-8572-00d656ff55ab" />

In the multiQC report, there are many missing BUSCOs.

In the string `"busco": "C:51.6%[S:50.8%,D:0.1%],F:46.8%,M:2.4%,n:124",`, the identified BUSCOs were 51.6% complete. 50.8% were complete singletons, 0.1% were complete duplicates. 46.8% were fragmented, and 2.4% were missing.

Poor quality reads can impact each score. Contaminated isolates will have more duplicate values. Low coverage will result in more missing BUSCOs.

## CirculoCov

[CirculoCov](https://github.com/erinyoung/CirculoCov) evaluates how well reads map to assemblies. 

These results are found in `${params.outdir}/${sample}/circulocov`, and the donut falls summary files `${params.outdir}/summary/donut_falls.{json,tsv}`.

### Good

- `nanopore_coverage` > 99 . This is the percentage of bases covered by at least one read.
- `nanopore_meandepth` > 50 . This means that an average of 50 reads covered every base for this contig (50 is a good metric, but 10 might be sufficient depending on the use-case).
- `nanopore_numreads` is the number of reads that mapped to each contig. This should be low (<5% of reads) where `contigs == "missing"`. 
- `illumina_numreads` is the number of reads that mapped to each contig from the Illumina reads (if supplied). This should be low (<5% of reads) where `contigs == "missing"`. 

### Not-as-good

All identified contigs should have a reasonable amount of depth and coverage. If a contig/row has low coverage or depth, the reads do not actually support that contig and it is likely a bioinformatic artifact.

When the Nanopore and Illumina reads are not from the same isolate, the `*numreads` columns for the "all" and "missing" rows can be compared.
- If `nanopore_numreads` is `39503` on the "missing" row and `188217` on the "all" row, 21.0% of the Nanopore reads didn't map to the assembly. This is often the case when the isolates are not the same species.

- If `illumina_numreads` is `1787665` on the "missing" row and `4021947` on the "all" row, 44.4% of the Illumina reads didn't map to the assembly. This is often the case when the isolates are not the same species.


## Dnaapler

[Dnaappler](https://github.com/gbouras13/dnaapler) reorients circular sequences to community-accepted starting positions. There is a `*reorientation_summary.tsv`

These results are found in `${params.outdir}/${sample}/dnaapler`, and the donut falls summary files `${params.outdir}/summary/donut_falls.{json,tsv}`.

### Good

```
Contig	Gene_Reoriented	Start	Strand	Top_Hit	Top_Hit_Length	Covered_Length	Coverage	Identical_AAs	Identity_Percentage
edge_1 length=5314428 circular=true gc_per=57.42	dnaA	4288360	reverse	sp~B5XT51~DNAA_KLEP3	467	467	100.0	465	99.57
edge_2 length=204325 circular=true gc_per=53.10	repA	37997	forward	UniRef90_Q6U5J6	336	336	100.0	327	97.32
edge_3 length=224564 circular=true gc_per=45.91	repA	21248	forward	UniRef90_A0A077W3J7	291	291	100.0	290	99.66
edge_4 length=177110 circular=true gc_per=54.50	repA	5006	reverse	UniRef90_A0A0E3KI91	297	297	100.0	296	99.66
```

### Not-as-good

When genes can not be found on assembled contigs for rotation.


## fastp/fastplong

[Fastplong](https://github.com/OpenGene/fastplong) and [Fastp](https://github.com/OpenGene/fastp) are used to filter input fastq files.

These results are found in `${params.outdir}/${sample}/{fastq,fastplong}` and the multiqc report.

### Good

![fastp_filtered_reads_plot](https://github.com/user-attachments/assets/74271141-914e-49ca-a585-a489c1eef175)

In this image from multiqc, reads are expected sizes and there is a low amount of duplication.

### Not-as-good

Short-reads for nanopore sequencing and/or high amounts of duplication for either Nanopore or Illumina sequencing.

## flye

[Flye](https://github.com/mikolmogorov/Flye) is the default assembler for Donut Falls. 

These results are found in `${params.outdir}/${sample}/flye/assembly_info.txt`

### Good

```
#seq_name	length	cov.	circ.	repeat	mult.	alt_group	graph_path
contig_4	4909300	137	Y	N	1	*	4
contig_2	252774	167	Y	N	1	*	2
contig_3	98347	134	Y	N	1	*	3
contig_5	91516	132	Y	N	1	*	5
contig_1	8346	174	Y	Y	1	*	1
```

In this example, contigs 4, 2, 3, and 5 have good evidence of being relevant.

### Not-as-good

In the above example, contig 1 is likely to be a bioinformatic artifact.

## gfastats

[Gfastats](https://github.com/vgl-hub/gfastats) is a great tool to summarize gfa files.

These results are found in `${params.outdir}/${sample}/gfastats` and the donut falls summary files `${params.outdir}/summary/donut_falls.{json,tsv}`.

### Good

```
Seq	Header	Comment	Total segment length	A	C	G	T	GC content %	# soft-masked bases	Is circular	
1	edge_1		8346	2029	2208	2068	2041	51.23	0	Y
2	edge_2		252774	62801	63560	67347	59066	51.79	0	Y
3	edge_3		98347	23736	25900	25000	23711	51.76	0	Y
4	edge_4		4909300	1210826	1241420	1242191	1214863	50.59	0	Y
5	edge_5		91516	22004	21949	23447	24116	49.60	0	Y
```
In this example, each contig has its own row with corresponding metrics. In general, segment length should make sense. There should be one contig that is about 5M bases and is much larger than the others for many of the bacterial organisms that we sequence. This is not true for all bacterial organisms.

### Not-as-good

When contigs are not circular and there is no clear chromosome. 

## mash

[Mash](https://mash.readthedocs.io/en/latest/) can quickly determine distances of sequences. This is used to evaluation how close input Nanopore and Illumina reads are.

These results are found in `${params.outdir}/${sample}/mash` and the donut falls summary files `${params.outdir}/summary/donut_falls.{json,tsv}`.

### Good

There is not a hard threshold, but generally the following values should be true.
- distance (fourth value) < 0.1
- p-value (fifth column) = 0

### Not-as-good

A mash distance above 0.1 should be worrisome. It indicates that either the two sets of files are not from the same isolate or there is contamination in at least one of them.

There is a hard filter of 0.5 in excluding Nanopore and Illumina fastq files from being part of the same processes.

## seqkit

[Seqkit](https://github.com/shenwei356/seqkit) is used in this workflow for general statistics on the input fastq files.

These results are found in `${params.outdir}/${sample}/seqkit` and the donut falls summary files `${params.outdir}/summary/donut_falls.{json,tsv}`.

### Good

```
sample	file	format	type	num_seqs	sum_len	min_len	avg_len	max_len	Q1	Q2	Q3	sum_gap	N50	N50_num	Q20(%)	Q30(%)	AvgQual	GC(%)	sum_n
1865001	1865001.fastq.gz	FASTQ	DNA	188676	1472497774	1000	7804.4	100240	3524.0	5921.0	10449.0	0	10824	14854	87.09	75.61	17.82	38.50	0
1865001	1865001-UT-M03999-230501_rmphix_R1.fastq.gz	FASTQ	DNA	344368	82803348	35	240.5	251	250.0	251.0	251.0	0	251	1	96.71	95.36	28.71	38.38	8015
1865001	1865001-UT-M03999-230501_rmphix_R2.fastq.gz	FASTQ	DNA	344368	82846002	35	240.6	251	250.0	251.0	251.0	0	251	1	88.28	84.52	23.86	38.46	8015
```

As an unofficial threshold, we recommend reads with an average length (avg_len) > 5,000 and to have over 150X coverage so that the workflow (especially rasusa) can be rerun when isolates do not fully assemble.

### Not-as-good

Shorter `avg_len` and `max_len` values.

Nanopore sequencing has increased in quality, and it may be best to question isolates with `AvgQual` scores < 15.