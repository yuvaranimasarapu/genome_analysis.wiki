### Differential Expression Analysis - Htseq and DESeq2
I knew that because of my not so goood maker annotated assembly, the Differential Expression anlaysis which is carried out on this will not be super great. I had 1401 genes annotated by Maker2 on which by DE analysis is based on.
DESeq2 generated three major plots visualizing the differential expression data, an MA-plot, PCA-plot and Heatmapp. 

The MA plot (Figure 6.1) shows the difference in expression between Aril and Leaf-Stem-Root data where the former (Aril, the fruit part) normalizes counts of the latter i.e. the non-fruits (the leaf, stem and root). This normalization can be seen along the Y axis where dots above the red line at y=0 were more highly expressed in non-fruits than fruit, whereas dots below y=0 were more highly expressed in fruit than in non-fruits. The dots in red show the results that are significant by p-value. The diagonal line could be a result of some genes with low read counts. This, I researched that could be avoided by removing genes with counts less than 10 which is something I would like to do again if I had the time.

![](https://github.com/yuvaranimasarapu/genome_analysis/blob/master/Results%20Images/Rplot.png)

**Figure 6.1: RPlot**

The PCA plot (Figure 6.2) show that aril is the most different in expression from the others grouped together, the root, leaf and stem. There might be differences in the growth pathways of aril and the other non-fruit parts and this results in variation in the expression of genes in these parts. Aril being a fruit part, comes quite later in the growth stages of a plant and this could be another explanation as well. There are also some genes highly expressed in leafs and not at all expressed in the others, which could be related to the photosynthesis process of leaves. It is highly likely that thses genes code for Chlorophyll production.

![](https://github.com/yuvaranimasarapu/genome_analysis/blob/master/Results%20Images/PCA_plot.png)

**Figure 6.2: PCA plot**

Heat maps(Figure 6.3) generated for the 20 most expressed genes show the likelihood of related genes within or between different groups as well as the difference in expression of a specific gene within or between groups. The heat mapp shows strong differences in expression between fruit and non-fruit tissues. This is self explanatory, as an aril, being a fruit part has very different catabolic pathways and comes later in the plant growth cycle. All models correspond to an annotated gene. One peculiar gene that drew my attention was Model817 (Figure 10), which was very highly expressed in the aril and off in the non-fruit tissues. This could be the gene responsible for expression of compounds that give the Durian fruit it's sulfury, onion like smell. These genes need not be in the other non-fruit parts and hence are not expressed in leaf, stem and the root. This is my hypothesis and could be checked by blasting the sequence which I did not do due to time constraints of the project.

![](  https://github.com/yuvaranimasarapu/genome_analysis/blob/master/Results%20Images/RPlot_20genes.png)

**Figure 6.3: Heat Map**