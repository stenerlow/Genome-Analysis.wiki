This a page where I summarize my results and lead a discussion around the parts of my work I found relevant. In the discussion I also bring up some interpretations of the results I produced. 
## Genome Assembly

Initially, the assembly seemed to have worked out well. No errors were produced and I received the expected output from both Canu and Pilon. Although using the online web tool for Quast, the follwing result (Figure 1) was obatined. 
![](https://github.com/stenerlow/Genome-Analysis/blob/master/images/statistics_quast_pilon_vs_reference.PNG)

_Figure 1 - Some statistics of the assemlby after Canu and Pilon._

The N50 value is ok but the number of contigs is far too many for it to be a good assembly. The assembly is fragmented, only containing a few large contigs and hundreds of small ones. The assembly was compared to the one the authors of the paper had made (Figure 2). 
![](https://github.com/stenerlow/Genome-Analysis/blob/master/images/cummulative_dist_pilon_vs_reference.PNG)

_Figure 2 - Contigs plotted towards genome length. Red line represents my assembly, black line the reference._

The reference consists only of one contig. This is not a result I could have expected as their assembly has been refined a lot, but 600+ contigs on the other hand is also far too many. From the graph, one can draw the conclusion that there are a few large contigs in the beginning, but quite rapidly the size of the contigs decline and remain very small. This can also be visualized when looking at the sequence in Artemis (Figure 3).
![](https://github.com/stenerlow/Genome-Analysis/blob/master/images/artemis_of_assembly.png)
_Figure 3 - Visualization of the assembly in Artemis_

Looking back at figure 2, another worrying discovery can be made. My assebly is around 5 Mbp larger than the reference. I discovered this rather late and wish I could have done something about it before the course ended, but I didn't. My hypothises about why my assemlby is so much larger mainly has to do with plants in general. Plants are known to have highly repetitive and heterozygous genomes [1]. This might have caused complications for the assembler, and if there are long repetitive sequences in parts of the genome, Canu could assemble more than what's actually there. A note to keep in mind is that the authors initially went with Canu for the assembly but chose to go forward with another assembler (FALCON) instead which was better adapted to the heterozygosity of Durian. Changing assembler seemed a bit too much to do in the short amount of time I hade left, but I could perhaps have looked more into the parameters on the assembly and performed trimming of the PacBio reads myself rather than letting Canu do it. It is also worth mentioning that PacBio inherently have a larger error rate than eg Illumina. Despite this, I have a very hard time seeing that such errors could screw up the assembly that much, especially considering correction was made with Illumina reads. 

## Transcriptome Assembly
As mentioned in the Methods, this was done using RNA-seq data from different tissues of the plant and doing a genome guided assembly using TopHat for alignment and Trinity for the actual assembly. Prior to the assembly I trimmed a pair of reads and the results can be seen in Figure 4. 
![](https://github.com/stenerlow/Genome-Analysis/blob/master/images/before_and_after_trimming.png)
_Figure 4 - At the top is an example of a read before trimming. Below is after trimming._

As one can see, the reads were already looking rather good before trimming as I also compared it to the ones that already had been trimmed, and it looked very similar. But I still figured that I wanted to try and see how good my reads could get by playing around with the thresholds. In order for the trimming to take affect on the already good reads I had to set the threshold very high, and this just caused the reads to decrease a lot in size, so I just settled with the initial trimming I had done, and the result is what you see at the bottom in figure 4. 

For the Transcriptome assembly, I started out with using all the RNA reads. This never worked for me as I ran out of disc space when using Trinity. After clarification from the TA:s I used only one read file from each tissue which made the assembly succeed. If I had the oppotunity in terms of disc space to use all RNA reads, I probably would have done so anyway, as it probably would have created a more accurate assembly. For the assembly I used a genome guided approach, and I think there are both pros and cons with this. The advantages are that we can greatly reduce the assembly time using genome guided approach, as the alternative is making a de novo transcriptome assembly. The purpose of the assembly also isn't to find splice variants in the transcriptome, but rahter to annotate my assembly, so I do believe that choosing genome guided was the right approach. The major downside of using the genome guided approach is that any errors that occur in the genome assembly will be propagated to the transcriptome assembly. Seeing it as the genome assembly I had was a lot larger than the reference's, de novo assembly could have been an option after all (but wasn't made). The assembly was evaluated with transrate (Figure 5).

![](https://github.com/stenerlow/Genome-Analysis/blob/master/images/transrate_output.PNG)

_Figure 5 - Output statistics after running Transrate on the transcriptome assembly._

## Genome Annotation
Unfortunately I don't have much to report on this part other than the attempts I did. After the first iteration of training with SNAP I continously received the error `0 genes, 0 OK, 0 warnings, 0 errors`. My attempts can be viewed in Methods, but in summary I tried re-doing it at least 5 times, at first with the same parameters, but towards the end I added protein sequences from a species of cotton, which supposedly could aid in the prediction. This did not work either and moving on to Augustus the problems continued. Augustus initially troubled me with first with write permissions and then extremely long runtimes. The permissions was apparantly due to some software update, but the long runtimes didn't really make sense as other groups had managed without (major) problems. My only theory behind this is that the problems originated from the weird genome (and thus weird transcriptome) assembly. That it somehow messed up the algorithm of both SNAP and Augustus so that the predicitons failed and the runtimes went on forever. One classmate with the same paper managed to get some predicitons in the end, but the resulting file was examined by the TA and the rest of us and it made no sense, not looking like a proper annotation. So for the differential expression, the author's annotation was used. 

## Differential Expression
I had decided to compare the expression in aril (fruit) against the expression in the 3 other tissues (leaf, root and stem). After counting with HTSeq and using DESeq2 to calculate statistical components of the differential expression I decided to first plot the result from PCA (Figure 6).
![](https://github.com/stenerlow/Genome-Analysis/blob/master/images/pca_diff_exp.PNG)
_Figure 6 - PCA of using the different tissues, here being labled as fruit and nonfruit._

This was a promising result, as fruit tissue was able to be separated from the other tissues using PC1, meaning that we have a difference in expression in the genes that display the most variance. This is further strengthened looking at the heatmap for all of the genes, Figure 7 below. 
![](https://github.com/stenerlow/Genome-Analysis/blob/master/images/heatmap_largePNG.PNG)
_Figure 7 - Heatmap of the expression in genes in the different tissues. Red color indicates a high expression levels and blue color indicates low expression levels._

The result from PCA are somewhat verified in the heatmap. We can see genes that are highly expressed in fruit tissue while not being so in the other tissues. This heatmap does does not however give any good indication on what genes are of the largest importance in the differential expression. For this, the 10 genes with the largest variance were filtered out and plotted in another heatmap (Figure 8).
![](https://github.com/stenerlow/Genome-Analysis/blob/master/images/heatmap_reduced.PNG)
_Figure 8 - Heatmap on the expression of the 10 genes with the largest variance. Red indicates high levels of expression and blue indicates low levels of expression._

The genes found were assumed to play the biggest role in differentiating the fruit tissue from the other tissues. The genes were compared to results from eggNOG that was used on the annotation to find hypothetical proteins. These were cross-referenced with Uniprot and articles to determine hypothetical functions, see table 1 below. 

Table 1 - Summary of some of the interseting genes provided by DESeq2.

| Gene | Protein | Function | Expression in fruit vs. non-fruit | 
| -------- | -------- | ------------------ | -------------------|
| LOC111305006 | Putative invertase inhibitor | Breaks down sucrose | High |
| LOC111313706 | Uncharacterized | N/A | High |
| LOC111308047 | Methionine gamma-lyase-like | Sulfuric pathways | High |
| LOC111315877 | NAC domain-containing protein 43-like | Shoot, stem development | Low |

The hypothetical proteins represented in the table were chosen as I believe they explain well why we see these expression levels. The putative invertase inhibitor breaks down sucrose to other sugars [2]. If the fruit has a phenotype of being sweet, high expression of an inhibitor that prevents the breakdown of sugars would make sense. Furthermore, the methionine gamma-lyase-like protein is speculated to play a role in the synthesis of volatile sulfuric compounds[3], and might be a contributing reason as to why the fruit smells so bad. Lastly, the low expression of NAC domain-containing protein 43-like also is in line with what one would expect in a fruit. The protein is believed to play a role in shoot and stem development in plants [4], something that isn't necessary in fruit tissue. Lastly, an uncharacterized protein was found, something that isn't totally out of line as Durian will have proteins unique to its species. 

## Conclusions
All in all it was fun to work with a eukaryotic genome, and the complications along the way is something I guess one need to get used to. The genome I assembled was larger than the reference, and seeing as it affects everything else along the pipeline I would have focused more on that in the beginning rather than rushing forward with the lab, if I had the opportuity to do it again. I managed to get some good results from the differential expression analysis, which I am happy with, albeit using the reference genome and annotation. The methionine gamma-lyase-like protein was even something that the authors higligthed in their paper, and I did not expect to find such acoding gene as I was only using 1 out of 600+ scaffolds. 


# References
[1] Kubis, S. ”Repetitive DNA Elements as a Major Component of Plant Genomes”. Annals of Botany 82 (december 1998): 45–55. https://doi.org/10.1006/anbo.1998.0779.

[2] Du, Liqin, Hao Pang, Zilong Wang, Jian Lu, Yutuo Wei, och Ribo Huang. ”Characterization of an Invertase with pH Tolerance and Truncation of Its N-Terminal to Shift Optimum Activity toward Neutral pH”. PLoS ONE 8, nr 4 (19 april 2013). https://doi.org/10.1371/journal.pone.0062306.

[3] Teh, Bin Tean, Kevin Lim, Chern Han Yong, Cedric Chuan Young Ng, Sushma Ramesh Rao, Vikneswari Rajasegaran, Weng Khong Lim, m.fl. ”The Draft Genome of Tropical Fruit Durian (Durio Zibethinus)”. Nature Genetics 49, nr 11 (november 2017): 1633–41. https://doi.org/10.1038/ng.3972.

[4] ”NAC domain (IPR003441) < InterPro < EMBL-EBI”. Visited 27 may 2019. https://www.ebi.ac.uk/interpro/entry/IPR003441.





