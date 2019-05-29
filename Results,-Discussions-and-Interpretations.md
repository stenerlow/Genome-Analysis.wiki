## Genome Assembly

Initially, the assembly seemed to have worked out well. No errors were produced and I received the expected output from both Canu and Pilon. Although using the online web tool for Quast, the follwing result (Figure 1) was obatined. 
![](https://github.com/stenerlow/Genome-Analysis/blob/master/images/statistics_quast_pilon_vs_reference.PNG)
_Figure 1 - Some statistics of the assemlby after Canu and Pilon_

The N50 value is ok but the number of contigs is far too many for it to be a good assembly. The assembly is fragmented, only containing a few large contigs and hundreds of small ones. The assembly was compared to the one the authors of the paper had made (Figure 2). 
![](https://github.com/stenerlow/Genome-Analysis/blob/master/images/cummulative_dist_pilon_vs_reference.PNG)
_Figure 2 - Contigs plotted towards genome length. Red line represents my assembly, black line the reference._
The reference consists only of one contig. This is not a result I could have expected as their assembly has been refined a lot, but 600+ contigs on the other hand is also far too many. From the graph, one can draw the conclusion that there are a few large contigs in the beginning, but quite rapidly the size of the contigs decline and remain very small. This can also be visualized ARTEMIS, ADD PICTURE HERE LATER. 

Looking back at figure 2, another worrying discovery can be made. My assebly is around 5 Mbp larger than the reference. I discovered this rather late and wish I could have done something about it before the course ended, but I didn't. My hypothises about why my assemlby as so much larger mainly has to do with plants in general. Plants are known to have highly repetitive and heterozygous. This might have caused complications for the assembler, and if there are long repetitive sequences in parts of the genome, Canu could assemble more than what's actually there. A note to keep in mind is that the authors initially went with Canu for the assembly but went with another assembler (FALCON) instead which was better adapted to the heterozygosity of Durian. 