# Pipeline

Here are the steps taken in order to complete the analyses documneted. Figure 1 displays a rough outline of the pipline. For a more detailed description of the work and decisions taken, please see the Work Log page.

![](https://github.com/stenerlow/Genome-Analysis/blob/master/pipeline.png)
_Figure 1 - Rough outline of the pipeline used to perfrom a whole genome assembly of Durian._ 

# Methods

Here are the software and steps taken described, accompanied with complications that was encountered during the course of the lab. For references to code and scripts, please see the repository's code section. 

## Genome Assembly

* PacBio long-reads with ~153x coverage was used for the assembly. The software utilized was Canu. Canu has built in correction and trimming of the reads. The assembly was estimted to take 17 h on 4 cores so a batch script was used, see `canu_assembly_sbatch_script.sh`.
* The resulting assembly from Canu was corrected with using Pilon. For the correction, Illumina reads with ~202x coverage was used. Before Pilon the Illumina reads were aligned to the assembly with BWA. 
* First, an index file of the assembly was created with `bwa index -a bwtsw my_assembly.fasta`. The flag bwtsw is used for large genomes. Next, for the actual alignment, the batch script `bwa_alignment.sh` was used. 
* The output was an alignment in .SAM format. The file was compressed to the binary format -BAM with `samtools view -S -b alignment_bwa.sam > alignment_bwa.bam`. The last step before Pilon was sorting the .BAM file with `samtools sort alignment_bwa.bam -o alignment_bwa.sorted.bam`. 
* Pilon was run with the sorted BAM file using the batch script `pilon_improvement.sh`, which summed up the genome assembly. 

## Trimming and quality assesment of RNA-seq reads

* Run Canu to get a first assembly of the the Pacbio reads, see `canu_assembly_sbatch_script.sh`. The result is a fasta sequence.
* Use Pilon to improve the assembly. To run Pilon a BAM-file is required. To get these the software BWA was used.
* With BWA I created an index file with the command `bwa index -a bwtsw "canu_assembly.fasta"`. The flag -bwtsw is used for large genomes. Seeing as I have a eukaryotic genome, I figured this flag was appropriate. In the same directory as the index files were created, Illumina reads were mapped to the assembly with the batch script `bwa_alignment.sh`. This generated a .SAM file
* The .SAM file was converted to .BAM with `samtools view -S -b alignment_bwa.sam > alignment_bwa.bam`. The .BAM file was sorter and indexed with the following commands. `samtools sort alignment_bwa.bam -o alignment_bwa.sorted.bam` and `samtools index -b alignment_bwa.sorted.bam`
* Now I was able to run Pilon to improve my assembly. This was done using the batch script `pilon_improvement.sh`.

This is a page documenting my pipeline, results and discussion for the project. 