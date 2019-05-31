Finally my assembly was ready for annotation. I chose to run eggNOGmapper on the NCBI reference genome from the paper and Maker2 on my genome guided assembly. I had some issue with Maker2 in the beginning so I did not run many steps in training my data. The reason why I chose to go with Maker is because it scales very large datasets, requires little training and uses mRNA-seq data to improve annotation quality.

I intitially had to do some processing on my Transcriptome assembly and for that, I used Trinity. Trinity is used to conduct de novo transcriptome assembly from RNA-seq data. I got a 720 contigs assembly unlike a 1-contig assembly which was obtained from the NCBI reference of the original paper. But I still proceeded with mine because the quality was decen, with a fairly good N50 count. There could have been much more sophisticated and intense tools used in the paper to assemble small contigs and this could be the reason they has only 1 contig. 
I also ran Transrate to analyse the quality of my genome guided transcriptome assembly (Figure 5).

![](https://github.com/yuvaranimasarapu/genome_analysis/blob/master/Results%20Images/transrate_results%20(2).png)

**Figure 5: Transrate output**

However, this was a drawback because I could not expect a very high quality result from the next steps in analysis that I was going to perform.

Now I could run Maker2. So, MAKER runs multiple independent gene callers and creates consensus predictions based on collective evidence. For this to work properly MAKER needs to be run several times accumulating more and more gene predicting evidence created along the way. I usually used first two out of the three gene predictors SNAP, AUGUSTUS and GeneMark to do this. Here are the steps I followed:

1. Run MAKER with my genome assembly and reference transcriptome assembly.
2. Train SNAP based on results from Step 1
3. Run MAKER with the training results from Step 2
4. Train AUGUSTUS a second time with results from Step 3
5. Run MAKER with the training results from Step 4

The bash script for Maker is "maker_scaffold6.sh" under Code section.