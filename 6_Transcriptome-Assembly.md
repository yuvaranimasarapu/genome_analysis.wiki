I chose to trim the RNAseq data that I was provided with using **Trimmomatic**. After running Trimmomatic, I inspected for the quality of the data using FastQC and ran it during both before and after trimming. 
The RNAseq data before trimming was of varied quality which improved after trimming and hence I proceeded with it for further analysis.
I chose to use Trimmomatic as it is very flexible and apt for trimming Illumina reads, what went well with my targetted data. 

It is not required for a bash script to run trimmomatic but the commands I had used are written in the 'trimmomatic_cmds.txt' file under the "Code" section.

Now, the last step before I could proceed with Annotation was to discover RNA splice sites de novo by mapping my transcriptome assembly to a reference genome. For this, I first aligned my Pilon improved assembly using Bowtie and then mapped it to my transcriptome assembly. This was done by running the tool TopHat. I chose this tool as it is fast and gives a higher throughput alignment.
The Bowtie2 alignment and anlaysis commands are in the file 'bowtie_commands.txt' under the "Code" section.
There are two bash code filed related to TopHat which I used, one to list and the other to loop through multiple RNA sequence.

Finally I checked the quality of the TopHat output assembly using QUAST which is a quality assessment tool for genome assemblies.