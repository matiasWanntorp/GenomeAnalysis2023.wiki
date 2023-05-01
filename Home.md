Welcome to the wiki for my project in Genome Analysis 2023!

Here you will find everything related to my project in Genome Analysis Spring of 2023. The **Project plan** contains my workflow, schedule and data management plan. The **Analysis** section contains a detailed walkthrough of each step in my analysis including all code that was used and the most important results. The **Report** is a comprehensive summary of the entire project, presenting all important aspects of the project but omitting used code and commands.

<img src=https://user-images.githubusercontent.com/119075087/226954613-c9abb51d-3fa4-4e81-8a2b-e1b536fad3e5.png  width="200" height="200">



1. [Project Plan](https://github.com/matiasWanntorp/GenomeAnalysis2023/wiki/1.-Project-Plan)
2. [Analysis](https://github.com/matiasWanntorp/GenomeAnalysis2023/wiki/2.-Analysis)
3. [Report](https://github.com/matiasWanntorp/GenomeAnalysis2023/wiki/3.-Discussion)
4. [Daily Log](https://github.com/matiasWanntorp/GenomeAnalysis2023/wiki/4.-Daily-Log)
5. [Refercences and software versions used](https://github.com/matiasWanntorp/GenomeAnalysis2023/wiki/5.-References-and-software-versions-used)


# Introduction

The durian fruit (*Durio zibethinus*), known for it's distinctive odor and flavor, is a popular fruit in Southeast Asia. However, not much research has been done on the genetics of the fruit. In 2017, Teh et al. sequenced and assembled the durian genome for the first time. Moreover, they assembled the durian transcriptome and analysed metabolic pathways related to fruit ripening, something which is especially interesting from an economical and agricultural perspective. 

Some obstacles are encountered in de novo genome assembly of durian. The plant is highly heterozygous, which can cause many genome assemblers to produce a low quality assembly (Teh et al. 2017). The heterozygosity will cause the assemblers to identify different alleles as different genes. As a consequence the assembler will position them at two different loci rather than identify them as belonging to the same. This issue can be dealt with in different ways. In the article by Teh et al. (2017) they used FALCON-unzip, which utilises phasing to counter issues introduced by heterozygosity. The authors also polish the assembly with Arrow and correct the assembly using Illumina reads.

# Aim

In this project I will reproduce part of the analysis done in the article by Teh et al. (2017). The aim of the project is three-fold:
1. The first goal is to produce a de novo genome assembly using [CANU](https://github.com/marbl/canu) followed by [Redundans](https://github.com/Gabaldonlab/redundans) to try and counter issues related to heterozygosity. The assembly will then be corrected using Illumina reads and [Pilon](https://github.com/broadinstitute/pilon). 
2. Secondly I will use RNA-data to analyse differential expression in different plant organs.
3. Finally, if time permits, I would like to try a second assembler ([wtdbg2](https://github.com/ruanjue/wtdbg2)) in order to be able to compare it with CANU. Moreover, the two assemblies should be evaluated using [BUSCO](https://github.com/WenchaoLin/BUSCO-Mod).

Due to time restrictions, only one chromosome will be used in the analysis. 