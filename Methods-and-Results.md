# Pipeline

Here are the steps taken in order to complete the analyses documneted. Figure 1 displays a rough outline of the pipline. For a more detailed description of the work and decisions taken, please see the Work Log page.

![](https://github.com/stenerlow/Genome-Analysis/blob/master/pipeline.png)
_Figure 1 - Rough outline of the pipeline used to perfrom a whole genome assembly of Durian._ 

# Methods

Here are the software and steps taken described, accompanied with complications that was encountered during the course of the lab. For references to code and scripts, please see the repository's code section. 

## Genome Assembly with evaluation

* PacBio long-reads with ~153x coverage was used for the assembly. The software utilized was Canu. Canu has built in correction and trimming of the reads. The assembly was estimted to take 17 h on 4 cores so a batch script was used, see `canu_assembly_sbatch_script.sh`.
* The resulting assembly from Canu was corrected with using Pilon. For the correction, Illumina reads with ~202x coverage was used. Before Pilon the Illumina reads were aligned to the assembly with BWA. 
* First, an index file of the assembly was created with `bwa index -a bwtsw my_assembly.fasta`. The flag bwtsw is used for large genomes. Next, for the actual alignment, the batch script `bwa_alignment.sh` was used. 
* The output was an alignment in .SAM format. The file was compressed to the binary format -BAM with `samtools view -S -b alignment_bwa.sam > alignment_bwa.bam`. The last step before Pilon was sorting the .BAM file with `samtools sort alignment_bwa.bam -o alignment_bwa.sorted.bam`. 
* Pilon was run with the sorted BAM file using the batch script `pilon_improvement.sh`, which summed up the genome assembly. 
* Using a web based platform for Quast some statistics for the assembly was acquired. The assembly was also compared with the reference that the researchers had made. 
* The assembly was visualized in Artemis and investigated for interesting features. 

## Trimming and quality assesment of RNA-seq reads

* All but one of the RNA-seq reads that had been provided had already been trimmed. The quality of this was assessed before trimming with FastQC: `fastqc -o ~/genome_analyses/analyses/05_fastqc/ SRR6040095_scaffold_10.1.fastq.gz SRR6040095_scaffold_10.2.fastq.gz`
* The reads were trimmed with Trimmomatic using `java -jar /sw/apps/bioinfo/trimmomatic/0.36/rackham/trimmomatic-0.36.jar PE -threads 2 -trimlog trimmomatic_log /home/osst6659/genome_analyses/data/raw_data/transcriptome/untrimmed/SRR6040095_scaffold_10.1.fastq.gz /home/osst6659/genome_analyses/data/raw_data/transcriptome/untrimmed/SRR6040095_scaffo ld_10.2.fastq.gz -baseout SR6040095_scaffold_10_trimmed LEADING:3 TRAILING:3`. Different thresholds on leading and trailing was tested.
* The quality was assessed again after trimming using FastQC like it had been before. 