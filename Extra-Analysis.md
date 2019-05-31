Since I am very interested in Phylogenies, I also wanted to do the extra analysis that the authors did. I chose to use IQTree analysis for this. Below are the steps that the authors performed which I referred to before running the IQTree analysis:
1. Gathered also 49 other genes from 11 taxa, along with the DNA raw data of Durian.
2. Used MUSCLE alignment for MSA of the genes in Step 1.
3. Used less stringent Curated GBlocks.

So, from here, I concatenated all these gene files in one using Geneious. I gave this large concatenation file as input to the maximum likelihood based IQTree. I chose to use IQTree since it is web based and hence has no computational dependency. It also generates a bash script that you could use later to run locally.
I could not decide on which substitution model to use so I chose to use IQTrees's feature -ModelFinder that finds the best model for you (Figure 8) and one does not need to explicitly mention any. 
I finally visualized the consensus tree using FigTree (Figure 9).

![](https://github.com/yuvaranimasarapu/genome_analysis/blob/master/Results%20Images/mode_table.pdf)

**Figure: Best Fit Models for 49 genes by IQTree**

### Results
After comparing my consensus tree with that in the paper, I observed one main difference in the placement of Coffee (Coffea canephora) which is found closer to Aradopsis thaliana in the original paper than in my resultant phylogeny tree. This could be because, in the paper, the authors used only one model HKY all over the tree but in my case, the model finder of IQTree chose a different substitution model best fit for each particular gene and hence the difference.

![](https://github.com/yuvaranimasarapu/genome_analysis/blob/master/Results%20Images/IQtree.jpg)

**Figure 9: Final Phylogeny Tree**