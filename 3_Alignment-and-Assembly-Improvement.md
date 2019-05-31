I used BWA or Burrow Wheeler Aligner for the alignment. It is a software package that maps low-divergent sequences to a much larger reference genome that it has built in. It outputs alignment in sam format that is read by samtools. BWA does not work well when the size of the genome goes beyond 4 GB but since my Scaffold06 is smaller, I chose to go with BWA.

The following is my BWA command:
_bwa mem /home/yuvarani/genomeanalysis/pacbio/pacbio_results/pacbio_assembly_scaffold6_190423/pacbio_assembly_scaffold6_190423.contigs.fasta \_
_/home/yuvarani/genomeanalysis/illumina/illumina_scaffold61P_rd.fastq.gz /home/yuvarani/genomeanalysis/illumina/illumina_scaffold62P_rd.fastq.gz > /home/yuvarani/genomeanalysis/analysis/bwa_res.sam_

I gave in the PacBio contigs and Illumina files all in FASTQ format as input to the BWA aligner.

Then I tried to improve the genome assembly even better using the Pilon software. It helped me polish my assembly (Figure 3.1 and 3.2) which is what Pilon specializes in. Pilon is great when it comes to improvement of _de novo_ assemblies. It corrected my genome assembly by detecting variants of multiple sizes including large insertions and deletions that could have prevailing.
The Pilon bash code resides in the pilon_scaffold6.sh file in the 'Code' section.

![](https://github.com/yuvaranimasarapu/genome_analysis/blob/master/Results%20Images/quastpilon__without_reference.PNG)

**Figure 3.1: Pilon assembly and ncbi reference assembly quality check**

The following is the command for running Pilon on the draft genome assembly being targeted:
_pilon --genome /home/yuvarani/genomeanalysis/pacbio/pacbio_results/pacbio_assembly_scaffold6_190423/pacbio_assembly_scaffold6_190423.contigs.fasta --bam /home/yuvarani/genomeanalysis/analysis/bwa_pacill_assembly_scaf6.sorted.bam --output pilon_improved_scaffold6 --outdir /home/yuvarani/genomeanalysis/analysis --diploid --threads 4_

![](https://github.com/yuvaranimasarapu/genome_analysis/blob/master/Results%20Images/quastpilon_reference.PNG)

**Figure 3.2: Pilon assembly and ncbi reference assembly quality check**
