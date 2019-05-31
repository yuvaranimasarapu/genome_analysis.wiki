Finally my assembly was ready for annotation. I chose to run eggNOGmapper on the NCBI reference genome from the paper and Maker2 on my genome guided assembly. I had some issue with Maker2 in the beginning so I did not run many steps in training my data. The reason why I chose to go with Maker is because it scales very large datasets, requires little training and uses mRNA-seq data to improve annotation quality.

I intitially had to do some processing on my Transcriptome assembly and for that, I used Trinity. Trinity is used to conduct de novo transcriptome assembly from RNA-seq data. 

Now I could run Maker2. So, MAKER runs multiple independent gene callers and creates consensus predictions based on collective evidence. For this to work properly MAKER needs to be run several times accumulating more and more gene predicting evidence created along the way. I usually used first two out of the three gene predictors SNAP, AUGUSTUS and GeneMark to do this. Here are the steps I followed:

1. Run MAKER with my genome assembly and reference transcriptome assembly.
2. Train SNAP based on results from Step 1
3. Run MAKER with the training results from Step 2
4. Train AUGUSTUS a second time with results from Step 3
5. Run MAKER with the training results from Step 4

The bash script for Maker is "maker_scaffold6.sh" under Code section.