# Pipeline

Here are the steps taken in order to complete the analyses documented. Figure 1 displays a rough outline of the pipline. For a more detailed description of the work, decisions taken and encountered problems, please see the Work Log page.

![](https://github.com/stenerlow/Genome-Analysis/blob/master/images/pipeline.png)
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
* The reads were trimmed with Trimmomatic using `java -jar /sw/apps/bioinfo/trimmomatic/0.36/rackham/trimmomatic-0.36.jar PE -threads 2 -trimlog trimmomatic_log /home/osst6659/genome_analyses/data/raw_data/transcriptome/untrimmed/SRR6040095_scaffold_10.1.fastq.gz /home/osst6659/genome_analyses/data/raw_data/transcriptome/untrimmed/SRR6040095_scaffo ld_10.2.fastq.gz -baseout SR6040095_scaffold_10_trimmed LEADING:3 TRAILING:3`. Different thresholds on leading and trailing was tested. For this the script `trimmomatic.sh` was used. 
* The quality was assessed again after trimming using FastQC like it had been done before trimming. 

## Transcriptome assembly and evaluation

* For the transcriptome assembly, trimmed paired-end RNA-seq reads was used from 4 different parts of the plant. The parts were root, leaf, stem and aril (fruit). There were reads from fuits of different origin available, but only one was necessary for the transcriptome assembly.
* As a genome assembly already had been performed, it was deemed appropriate to do a genome guided assembly of the transcriptome rather than a de novo assembly. 
* To be able to do a genome guided assembly, the RNA reads was first aligned to the genome assembly. This was done with the software TopHat.
* To run TopHat, an index file of the genome assembly was needed. This was generated using the software Bowtie: `bowtie2 -build pilon_improved_assembly.fasta genome_index_base`. Several files neccessary for the aligment are created with the command, and they all will have the prefix specified (in this case 'genome_index_base')
* TopHat was run with the batch script `top_hat_alignment.sh` 
* The output from TopHat was 4 separate .BAM files. These were merged using samtools with `samtools merge /home/osst6659/genome_analyses/analyses/04_transcriptome_assembly/merged_tophat_out.bam \
/home/osst6659/genome_analyses/analyses/04_transcriptome_assembly/SCAFFOLD_0092/accepted_hits.bam \
/home/osst6659/genome_analyses/analyses/04_transcriptome_assembly/SCAFFOLD_0093/accepted_hits.bam \
/home/osst6659/genome_analyses/analyses/04_transcriptome_assembly/SCAFFOLD_0097/accepted_hits.bam \
/home/osst6659/genome_analyses/analyses/04_transcriptome_assembly/SCAFFOLD_0096/accepted_hits.bam` and the output was sorted with `samtools sort /home/osst6659/genome_analyses/analyses/04_transcriptome_assembly/merged_tophat_out.bam -o /home/osst6659/genome_analyses/analyses/04_transcriptome_assembly/merged_sorted_tophat.bam`.
* The transcriptome was assembled using the genome assembly's index files and the aligned RNA-seq reads, see `trinity.sh`. 
* The transcriptome assembly was assessed using the software Transrate with `transrate --assembly Trinity-GG.fasta`

## Genome annotation

* The annotation was done using Maker. Initially, control files were created with the command `maker -CTL`.
* The `maker_opts.ctl` was edtited to point to contain the file path to the genome assembly and the transcriptome assembly respectively. EST parameter was set to 1 as the annotation was guided with a transcriptome. The command `maker` in the batch script `maker_1.sh` was run. Every time the command maker was run, backups were created of the output. 
* Next prediction of genes was made using SNAP. In the resulting output directory the following commands were run: 
1. `gff3_merge -d my_assembly_datastore_index.log`
2. `maker2zff my_assembly.all.gff`
3. `fathom genome.ann genome.dna -validate > snap_validate_output.txt`
4. `fathom genome.ann genome.dna -categorize 1000`
5. `fathom uni.ann uni.dna -export 1000 -plus `
6. `forge export.ann export.dna`
7. `hmm-assembler.pl my_genome . > my_genome.hmm`
No errors were encountered, so no measures to remove errors were necessary. The `maker_opts.ctl` was edited to include the path to the `my_genome.hmm` file and `est2genome` and `protein2genome` were both set to 0. 
* The command `maker` was run again with the same batch script `maker_1.sh`. 
* Steps 1-3 above was repeated on the output fron the new maker run. This resulted in a prediciton of 0 genes, 0 warnings and 0 errors. After consultation with the TA:s, the process should be repeated from the start as the problem had an unknown source. 
* Multiple attempts were made but all ended up with 0 genes. Attempts were made to add protein sequences from a species of cotton to see if SNAP could produce any predicted genes. This was not the case and the decision to move on with another predictor was made. 
* The .zff file that SNAP generated was converted to a fromat more familiar to Augustus using the script `zff2augustus_gbk.pl` and writing its result to a file with the command `zff2augustus_gbk.pl > augustus.gbk`
* Next, the following commands were used to split the data into training and test sets, perform training and testing, optimizing and testing again:
1. `perl randomSplit.pl augustus.gbk 100`
2. `etraining --species=arabidopsis augustus.gbk.train`. The species arabidopsis was used as it is closely related to Durian
3. `augustus --species=arabidopsis augustus.gbk.test | tee first_training.out`
4. `optimize_augustus.pl --species=arabidopsis augustus.gbk.train `. This caused issues with write persmissions, which were solved by copying Augustus config file, changing permissions to the arabidopsis species directory and running the command with the flag --AUGUSTUS_CONFIG_PATH="path_to_the_copied_config_directory"
5. `etraining --species=arabidopsis augustus.gbk.train`
6. augustus --species=arabidopsis augustus.gbk.test | tee second_training.out
* In the `maker_opts.ctl` file, the line `augustus_species` was changed to arabidopsis and the line `keep_preds` changed from 0 to 1
* `maker_1.sh` was run again. It was set to run for 20 h but timed out before it could finish. 
* Maker was attempted several times but never succeeded, leaving only an initial, untrained SNAP prediction for annotation. Time was running out and the assessment that the inital SNAP annotation would just cause more problems was made. In order to have time to do differential expression, the annotation that the researchers from the paper had made was taken instead from NCBI.

## Differential Expression

* Since the annotation had been taken from NCBI, the RNA reads had to be aligned to the assembly they had made as well. Like previously, from the NCBI assembly, an index file was created with `bowtie2 -build ncbi_ref.fasta genome_index_base`.
* Using TopHat and the script `tophat_sort.sh`, the RNA reads were aligned to there reference genome and sorted in on go. 
* The software to count the expression of the RNA reads was HTSeq. This assumes a .gtf format on the annotation and that the genes are sorted by name as default. The latter was an easy fix by adding an -n flag on the sorting. The annotation from NCBI was on .gff3 format, so it needed to be converted to .gtf. This was done with `gffread my.gff3 -T -o my.gtf`
* Before running HTSeq, a decision on what differential expression to be investigated had to be made. It was determined to find out the differences in expression between fruit tissue and the other plant parts. For this, the following reads were used: SRR6040092_scaffold_10 (leaf RNA), SRR6040093_scaffold_10 (root RNA), SRR6040096_scaffold_10 (stem RNA), SRR6040097_scaffold_10 (fruit RNA). The counting was made using the script `htseq_1.sh`. The result was 4 files conatining the counts of the expression for the different tissues.
* The results from HTSeq was used DESeq2, a package in R to determine the differential expression, using the script `deseq2.R`. The rough outline of the script is merging counts and attaching conditions to each count (ie. fruit and non-fruit), perfrom differential expression, plot PCA result and produce heatmaps, both for all genes as well as for the top 10 genes displaying the largest variance. 
* The annotation was run through eggNOGMapper to find out the function of the genes in the annotation. The genes that were found in the latter heatmap (with the largest variance) were matched to the result from eggNOG, The function was also cross-referenced using UniProt. 


