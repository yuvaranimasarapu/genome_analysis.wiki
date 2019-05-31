I chose to trim the RNAseq data that I was provided with using **Trimmomatic**. This is because I could see variations (Figure 4.1) in quality of reads when ran a FastQC report on them, especially the longer reads. 

![](https://github.com/yuvaranimasarapu/genome_analysis/blob/master/Results%20Images/untrimmed_rna_seq.PNG)

**Figure 4.1: FastQC on untrimmed RNAseq reads**

After running Trimmomatic, I ran a FastQC report again (Figure 4.2) and now the quality was good to proceed. 
I chose to use Trimmomatic as it is very flexible and apt for trimming Illumina reads, what went well with my targetted data. 
It is not required for a bash script to run trimmomatic but the commands I had used are written in the 'trimmomatic_cmds.txt' file under the "Code" section.

![](https://github.com/yuvaranimasarapu/genome_analysis/blob/master/Results%20Images/trimmed_transcriptome.PNG)

**Figure 4.2: FastQC on untrimmed RNAseq reads**

Now, the last step before I could proceed with Annotation was to discover RNA splice sites de novo by mapping my transcriptome assembly to a reference genome. For this, I first aligned my Pilon improved assembly using Bowtie and then mapped it to my transcriptome assembly. This was done by running the tool TopHat. I chose this tool as it is fast and gives a higher throughput alignment.
The Bowtie2 alignment and analysis commands are in the file 'bowtie_commands.txt' under the "Code" section.
There are two bash code filed related to TopHat which I used, one to list and the other to loop through multiple RNA sequence.

Finally I checked the quality of the TopHat output assembly using QUAST which is a quality assessment tool for genome assemblies.