### Purpose
The main objective behind this project is to work on the paper "The draft genome of tropical fruit durian (Durio zibethinus)" by reproducing the tasks done. The tasks can be divided into two basic groups - The genome assembly and the transcriptome assembly. 
Extra analysis includes creating phylogeny tree of durian with its closest relatives from 11 taxa.

### Basic Analysis
Due to the huge size of the Durian genome which is close to 190 gigabytes, I worked on a smaller version of the same called Scaffold06. 

![](https://github.com/yuvaranimasarapu/genome_analysis/blob/master/Results%20Images/Workflow.jpg)

The below tasks come under basic analysis:
1. Raw data collection and understanding it.
2. Pre processing and Quality Controls.
	* Sequencing PacBio reads
	* PacBio reads correction using Illumina
	* FastQCheck on PacBio and Illumina.
	* Assembling the genome using Canu.
3. Alignment using BWA.
4. Assembly improvement using Pilon.
5. Transcriptome assembly - Mapping of trimmed RNAseq data with Pilon improved assembly on Tophat.
6. Quality check on the transcriptome assembly using QUAST.
7. Structural and Functional Annotation using eggNOGmapper and Maker2.
8. Differential Expression analysis - Read count and expression analysis.
9. Results Interpretation

### Extra Analysis
1. Concatenation of gene files from 11 taxa.
2. Running web based IQTree on the concat file.
3. Interpretation of the resultant phylogeny tree.