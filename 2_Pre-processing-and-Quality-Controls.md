### Data provided
1. Untrimmed DNA raw data
2. Trimmed RNAseq data from 4 tissues of Durian - Aril, Leaf, Stem and Root.

### Pre processing and Quality Controls
I worked on the untrimmed DNA and trimmed RNAseq data called Scaffold06 of which I created soft links to my home folder
_/home/yuvarani/genomeanalysis/_. 
I used **PacBio sequencing** to start with my Scaffold06 genome. It is one of the long-read sequencing software techniques that simplifies de novo assembly. It allows direct sequencing of DNA and achieve long sequencing reads with uniform coverage. PacBio does not compromise on throughput and accuracy.

![](https://github.com/yuvaranimasarapu/genome_analysis/blob/master/Results%20Images/pacbio_result.PNG)

**Figure 1: FastQC report for PacBio reads**

**Illumina sequencing** generates accurate sequence of genomes and makes comparison of DNA possible. Here, I used Illumina to correct PacBio reads since these typically have a low initial quality (Figure 1) and need some type of correction with shorter sequences [2]. With Illumina, the per base sequence quality, per base quality scores, per sequence GC content increased from that of PacBio reads making the genome even better to use for further analysis.
I checked the quality through FastQC which is basically a tool for Quality control and assessment.

![Figure 2: FastQC for Illumina corrected PacBio reads](https://github.com/yuvaranimasarapu/genome_analysis/blob/master/Results%20Images/Illumina_result.PNG)

**Figure 2: FastQC for Illumina corrected PacBio reads**

I used **Canu assembler** which specializes in assembling PacBio sequences. It operates in three phases: correction, trimming and assembly. The correction phase includes improving the accuracy of bases in reads, the trimming phase trim reads to the portion that appears to be high-quality sequence, removing suspicious regions and the assembly phase orderr the reads into contigs, generate consensus sequences and create graphs of alternate paths.
The input to canu was the Illumina corrected PacBio reads (Figure 2) that I gave in FASTQ format.
The reason why I chose canu assembly is because it auto-detects computational resources and scales itself to fit, using all of the resources available and this made it reasonable for the size of my assembly. 

The shell script that I ran for canu assembly is in the code section of this git with the name '_canu_scaffold6.sh_' and the main command for running command is as below:

_canu -p pacbio_assembly_scaffold6_190423 -d /home/yuvarani/genomeanalysis/pacbio/pacbio_results/pacbio_assembly_scaffold6_190423 genomeSize=30M -pacbio-raw /home/yuvarani/genomeanalysis/pacbio/pacbio_scaffold6_rawdata.fq.gz_

All the results and corresponding screenshots are in the "Results" page.

