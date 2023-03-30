#### This page contains some analysis I did simply to try things out and experiment a bit. 

### Useless things I did

### Experimental CANU assemblies

I estimated the genome size using k-mers (28.5 mBP) but in the official analysis I didn't use this genome size. Instead I used the size of scaffold 06 as found on NCBI in the hopes of producing a better assembly. However, before I realized that i could simply look on NCBI to fins a more accurate genome size I ran two genome assemblies using CANU. The first one used the following command:

```
canu -p canu_assembly -d $OUTPUT maxThreads=4 genomeSize=28.5m -pacbio-raw $INPUT
```

The second one was an attempt to deal with heterozygosity, something which was suggested on the [CANU FAQ page](https://canu.readthedocs.io/en/latest/faq.html#my-genome-size-and-assembly-size-are-different-help) under "For polyploid genomes". While it says that it should be used for polyploid genomes I found a separate [page](https://github.com/marbl/canu/issues/1468) where it was recommended for heterozygous genomes aswell. I simply wanted to see what happened if I used those parameters followed by Redundans to reduce the genome size. The following command was used for this CANU assembly:

```
canu -p canu_assembly -d $OUTPUT maxThreads=4 genomeSize=28.5m corOutCoverage=200 "batOptions=-dg 3 -db 3 -dr 1 -ca 500 -cp 50"  -pacbio-raw $INPUT
```

#### Assembly statistics
##### The first assembly (default parameters)

[UNITIGGING/CONSENSUS]

Found, in version 2, after consensus generation:

contigs:      760 sequences, total length 35149538 bp (including 30 repeats of total length 387032 bp).

bubbles:      202 sequences, total length 3990638 bp.

unassembled:  7452 sequences, total length 46354512 bp.

##### The second assembly (heterozygous parameters)

[UNITIGGING/CONSENSUS]

Found, in version 2, after consensus generation:
contigs:      930 sequences, total length 37014830 bp (including 19 repeats of total length 261236 bp).

bubbles:      445 sequences, total length 8155868 bp.

unassembled:  9995 sequences, total length 51462148 bp.

### Testing redundans on weird CANU assembly
Out of the unused assemblies I only tested Redundans on the second assembly (the one with parameters adjusted for polyploidy) to see how good it was at reducing the draft assembly size by comparing to expected genome size.

Below is the command used to run redundans: 

```
redundans.py -v -i /home/matia/GenomeAnalysis2023/data/DNA_raw_data/illumina_data/illumina_scaffold_06.1P.fastq.gz /home/matia/GenomeAnalysis2023/data/DNA_raw_data/illumina_data/illumina_scaffold_06.2P.fastq.gz -f /home/matia/GenomeAnalysis2023/analysis/genome_assembly/assembly_canu/02_canu_assembly/02_canu_assembly.contigs.fasta -t 2 -o /home/matia/GenomeAnalysis2023/analysis/genome_assembly/polishing_redundans/02_redundans
```
The statistics reported below is output by Redundans while it runs however the last one, denoted "STATISTICS" is probably the most interesting.

REDUCTION:
#file name|	genome size|	contigs	|heterozygous size	[%]|	heterozygous contigs	[%]|	identity [%]|	possible joins|	homozygous size	[%]|	homozygous contigs	[%]
--|--|--|--|--|--|--|--|--
contigs.fa|	45170698|	1375|	14562593|	32.24|	920|	66.91|	93.168|	0|	306081067.76|	455|	33.09

PARAMETER ESTIMATION
FastQ files |	read length|	median	|mean	|stdev|	FF|	FR|	RF|	RR
--|--|--|--|--|--|--|--|--
illumina_scaffold_06.1P.fastq.gz illumina_scaffold_06.2P.fastq.gz|	149|	224	|854.12|	13243.80|	56|	9670|	220|	54

SCAFFOLDING
FastQ files|	read length|	median|	mean|	stdev|	FF|	FR|	RF|	RR
--|--|--|--|--|--|--|--|--
illumina_scaffold_06.1P.fastq.gz illumina_scaffold_06.2P.fastq.gz	|149|	224854.12|	13243.80|	56	|9670	|220|	|54

GAP CLOSING

FINAL REDUCTION
| #file name | genome size | contigs | heterozygous size | [%] | heterozygous contigs | [%] | identity [%] | possible joins | homozygous size | [%] | homozygous contigs | [%] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| scaffolds.filled.fa | 30608596 | 453 | 114786 | 0.38 | 12 | 2.65 | 81.093 | 0 | 30493810 | 99.62 | 441 | 97.35 |


STATISTICS
| #fname | contigs | bases | GC [%] | contigs >1kb | bases in contigs >1kb | N50 | N90 | Ns | longest |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 02_canu_assembly.contigs.fasta | 1375 | 45170698 | 30.948 | 1375 | 45170698 | 216765 | 11827 | 0 | 1990022 |
| contigs.fa | 1375 | 45170698 | 30.948 | 1375 | 45170698 | 216765 | 11827 | 0 | 1990022 |
| contigs.reduced.fa | 455 | 30608105 | 31.087 | 455 | 30608105 | 489089 | 17158 | 0 | 1990022 |
| _sspace.1.1.fa | 453 | 30608595 | 31.087 | 453 | 30608595 | 495427 | 17271 | 490 | 1990022 |
| _sspace.1.2.fa | 453 | 30608595 | 31.087 | 453 | 30608595 | 495427 | 17271 | 490 | 1990022 |
| scaffolds.fa | 453 | 30608595 | 31.087 | 453 | 30608595 | 495427 | 17271 | 490 | 1990022 |
| _gapcloser.1.1.fa | 453 | 30608596 | 31.086 | 453 | 30608596 | 495427 | 17271 | 172 | 1990022 |
| scaffolds.filled.fa | 453 | 30608596 | 31.086 | 453 | 30608596 | 495427 | 17271 | 172 | 1990022 |
| scaffolds.reduced.fa | 441 | 30493810 | 31.093 | 441 | 30493810 | 495427 | 17665 | 172 | 1990022 |

