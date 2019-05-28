# Pipeline

Here are the steps taken in order to complete the analyses documneted. Figure 1 displays a rough outline of the pipline. For a more detailed description of the work and decisions taken, please see the Work Log page.

![](https://github.com/stenerlow/Genome-Analysis/blob/master/pipeline.png)
_Figure 1 - Rough outline of the pipeline used to perfrom a whole genome assembly of Durian._ 

* Run Canu to get a first assembly of the the Pacbio reads, see `canu_assembly_sbatch_script.sh`. The result is a fasta sequence.
* Use Pilon to improve the assembly. To run Pilon a BAM-file is required. To get these the software BWA was used.
* With BWA I created an index file with the command `bwa index -a bwtsw "canu_assembly.fasta"`. The flag -bwtsw is used for large genomes. Seeing as I have a eukaryotic genome, I figured this flag was appropriate. In the same directory as the index files were created, Illumina reads were mapped to the assembly with the batch script `bwa_alignment.sh`. This generated a .SAM file
* The .SAM file was converted to .BAM with `samtools view -S -b alignment_bwa.sam > alignment_bwa.bam`. The .BAM file was sorter and indexed with the following commands. `samtools sort alignment_bwa.bam -o alignment_bwa.sorted.bam` and `samtools index -b alignment_bwa.sorted.bam`
* Now I was able to run Pilon to improve my assembly. This was done using the batch script `pilon_improvement.sh`.

This is a page documenting my pipeline, results and discussion for the project. 