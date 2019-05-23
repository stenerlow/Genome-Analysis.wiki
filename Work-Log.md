# April
## Week 14

<hr> 

### Thursday 2019-04-04
* Started of by creating soft links to all the raw data files to my project folder
* Cleared up some misunderstandings regarding which analyses we were supposed to run. We reached the conclusion that Canu will handle the quality control and trimming for the PacBio reads, we will have to do trimming of the Illumina reads and no trimming/quality control will be needed for the transcriptome reads-
* Read up some on Canu. Decided that reading on anything other than the default parameters would have to wait. I decided that the first runs would run on the default parameters and make modifications in runs of the future. 
* Before running a batch job, I tried running Canu on just one read from the scaffold. The runs seemed to finish but I received an error message saying that no plots could be created and that division by 0 was not allowed. i asked one of the TAs and we figured that it might have to do with the run only using one read. 
* Somewhat assured that the program would run smoothly I created a batch script called `canu_assembly_sbatch_script.sh` that can be found in my repository. The program queued my first job to perform the genome assembly of the PacBio raw_data.

<hr>

### Friday 2019-04-05
* Briefly viewed the result from the genome assembly and tried to get a grip on what had been done. Had received many output files but it seemed like the *.contig.fasta was the actual assembly
* Next step was to do Pilon to correct the assembly with Illumina reads. Pilon requires .BAM files as input, which I had none of from the output of the assembly. BAM files are alignment files, so before doing Pilon I needed to do an alignment of the Illumina reads with the PacBio assembly. This can be done using the software BWA. 
* BWA was somewhat complicated to understand in terms of input parameters. Following a guide I initially made an index run (bwa index) with the pacbio assembly, which created various output files that supposedly was to be used in a following run. The line that was used was bwa index -a bwtsw "assembly file". The "bwtsw" flag is used for large genomes, the flag "is" used for small genomes. 
* The result from the index run were used as input in the next run using bwa mem. Additionally, the paired Illumina reads was also used as input. This run was estimated to take >1 h to run and the time left on the lab was less than that. So, a batch script was created and the run was queued. 

<hr>

## Week 15

<hr>

### Thursday 2019-04-11

<hr>

* Viewed the result from BWA, which had created a file with the extension .sam. In order to use this file in the Pilon correction, a compressed version of the sam file was needed with the extension .bam. This was done using the module samtools, by writing the following line in the command line: `samtools view -S -b alignment_bwa.sam > alignment_bwa.bam`
* Pilon also required sorted and indexed files. This was done by running the following commands: `samtools sort alignment_bwa.bam -o alignment_bwa.sorted.bam` and 'samtools index -b alignment_bwa.sorted.bam
* Now Pilon was read to be used. This was done using the following command: `pilon --genome /home/osst6659/genome_analyses/analyses/02_pacbio_illumina_alignment/2019_04_04_scaffold_10_pacbio_assembly.contigs.fasta --bam /home/osst6659/genome_analyses/analyses/02_pacbio_illumina_alignment/alignment_bwa.sorted.bam --output pilon_improved_assembly --outdir /home/osst6659/genome_analyses/analyses/02_pacbio_illumina_alignment/Pilon_improvement/ --diploid --threads 2`
This seemed to fail due to high memory usage (which might be due to each core haing a reserved RAM?). In order to fix this, I ran a batch script instead called `pilon_improvement.sh`, running on 4 cores.

<hr>

### Friday 2019-04-12
* I picked up where i left yesterday and decided to beging with the transcriptome assembly before doing the genome annotation. We had to fastq files that needed trimming before doing assembly, so that became my first task. I used Trimmomatic/0.36 and used the following commad to run it: `java -jar /sw/apps/bioinfo/trimmomatic/0.36/rackham/trimmomatic-0.36.jar PE -threads 2 -trimlog trimmomatic_log /home/osst6659/ge`
`nome_analyses/data/raw_data/transcriptome/untrimmed/SRR6040095_scaffold_10.1.fastq.gz /home/osst6659/genome_analyses/data/raw_data/transcriptome/untrimmed/SRR6040095_scaffo`
`ld_10.2.fastq.gz -baseout SR6040095_scaffold_10_trimmed LEADING:3 TRAILING:3`
* Next, I wanted to do the transcriptome assembly. This was to be done using TopHat. TopHat requires a bowtie index file. THis was created from the assembled genome using the following command: bowtie2 -build pilon_improved_assembly.fasta genome_index_base
* Now TopHat was next. 

<hr>

## Week 17

### Wednesday 2019-04-24

* Ran my batch script `top_hat_alignment.sh`. Some error in the -o flag must have been present, as the script just wrote the result to a tophat_out directory, meaning that each successive sequence result was overwritten. 
* The script looked fine but i changed the order of the flags, hope it will work out better
* Ran FastQC on the untrimmed transcriptome sequences with the following command: `fastqc -o ~/genome_analyses/analyses/05_fastqc/ SRR6040095_scaffold_10.1.fastq.gz SRR6040095_scaffold_10.2.fastq.gz'. The results are located in the directory /05_fastqc`
* Tried running several batch scripts with somw improvements but they all failed. Read the slurm report and I git the error disc quota exceeded. I also tried pulling from my github which also generated the same message. THe files on github are smaller than 1 Mb so it seemed very strange.

<hr> 

### Thursday 2019-04-25

* Using the 'uquota' command, I found out that i  had occupied 28 Gb out of the 32 available. This does not explain why I couldn't pull from git yesterday, but when I tried today, it worked. 
* I took the opportunity to free up some space by deleting some large files that I believed I didn't need. I removed over 10 Gb of data, but running the uquota command again, the 28 Gb hadn't changed. Hopefully, this was just due to some delay on Uppmax's side. 
* Fixed the issue with tophat and it completed sucessfully, using the script `top_hat_alignment.sh`
* Tried running Trinity with the output files from tophat. I sorted the bam files first before using them in Trinity. I used the Trinity.sh batch script
* The run failed, saying that the disc quota was exceeded.

<hr>

## Week 18

### Thursday 2019-05-03

* All the runs with Trinity so far have failed and the error says disc quota exceeded eveery time. I got the tip to merge all the BAM files from tophat into one. This, in fact, was supposedly what I should have done from the start
* I also had a theory that the scaffold that I had trimmed myself (Scaffold 95) contained some error (this was before i got the tip to merge). So I decided to redo it, this was done with the following command: `java -jar /sw/apps/bioinfo/trimmomatic/0.36/rackham/trimmomatic-0.36.jar PE -threads 2 -trimlog trimmomatic_log /home/osst6659/ge nome_analyses/data/raw_data/transcriptome/untrimmed/SRR6040095_scaffold_10.1.fastq.gz /home/osst6659/genome_analyses/data/raw_data/transcriptome/untrimmed/SRR6040095_scaffo ld_10.2.fastq.gz -baseout SR6040095_scaffold_10_trimmed LEADING:3 TRAILING:3`. I expected running tophat on the trimmed scaffold 95 to be rather quick on one of the worker nodes, but it took the entire lab and I got nothing more done. At the end I sent away the batch script temp_tophat.sh to do it instead. 

<hr>

### Friday 2019-05-03

* Using a batch script I merged and sorted my BAM files using the script `merge_sort_bam.sh`
* Also using a batch script I tried running Trinity on the output of the `merge_sort_bam.sh`. Prior to this I also removed as much files as I dared from UPPMAX, leaving only 10 GB out of 32 Gb occupied. 

<hr>

## Week 19

### Tuesday 2019-05-07

* Had a discussion with one of the TA:s regarding how we were supposed to move on with this problem. He suggested that we normalize our reads as we are not interested in the differential expression at this stage of the lab. UInfourtunately, we realized that normalixation is done by default in the latest verison of trinity. 
* Next, he suggested that we use the flag --full_cleanup, which makes the command only retain the fasta file at output. I changed my trinity.sh batch script accordingly and queued the batch script. The script has been started and I am now waiting for the result.
* The flag didn't work so I was suggested to move everything that wasn't necessary for the run to my own computer. I did that leaving about 25 GB free on the Uppmax computer, but the run failed after 2 hours again.

### Thursday 2019-05-09

* Another participant on paper 5 had some discussion with the TA:s and course administrator to try solve the problems. 
* After some sharing of my data and what procedures I had taken with this student they figured that all RNA reads were not supposed to be used. 


More specifically the different read-files originate from different parts of the fruit:

* SRR6040092 contains leaf RNA
* SRR6040093 contains root RNA
* SRR6040096 contains stem RNA
* The rest of the files are all aril RNA
This meant that tophat is only to be used on four files instead of all nine like we had done previously

### Friday 2019-05-10

* Tried running a script doing all the analysis prior to Trinity as well as running trinity in the same script called `tophat_mergeSort_bam_trinity.sh`. I chose scaffolds 0092, 0093, 0094 and 0096. Everything worked but trinity, which again reached the max quota... 

### Sunday 2019-05-12

* I looked at the original sizes of the RNA reads and realized that 0094 was much larger than many of the other files, so i instead chose the smallest files, which were 0092, 0093, 0096 and 0097. Doing this Trinity was finally successful. 
* It was a bit unfortunate that neither the autors in the articel mentioned any of this and that our TA was not present when this problem occured. But nonetheless it's nice to have this step finished and I will now move on to doing the genome annotation using MAKER.

<hr>

## Week 20

### Monday 2019-05-13

* Evaluated the output of Trinity a bit more. The size seems to be around 10 Gb of data, but I don't know if all of it's necessary. I know that the file with .fasta extension is important, but that is only 20
* We got some advice from Alejandro that we should save backups bofre and after each time we run the `maker` command, as they had some issues last year when they ran augustus that caused the prediciton to have 0 hits and it overwrote they input files. 
* He also told us to only train with SNAP 2 times, as it otherwise would overtrain the predictor
* Started the first step of maker runnibg the command `maker -CTL` in my 08_genome_annotation directory, creating a few .ctl files
* In the `maker_opts.ctl` i changed the path to `genome='PATH'` and `est='PATH'` to match my genome assembly and trinity alignment. 

<hr>

### Wednesday 2019-05-15

* I created a copy of the output from the run above to make sure that if any errors occurred I would have a backup to fall back to. 
* I begun on step 2 in the guide but when I reached the step where to run the hmm using SNAP, I waited as other people with the same paper had encountered a problem where the prediction found 0 genes. So I figured I'd wait until the lab to find answers to this

<hr> 

### Thursday 2019-05-16

* The problem with 0 genes seems to just be due to some random occurence. So I just ran followed step 2 entirely and then queued a batch script `maker_2.sh` to run maker again with SNAP.

<hr>

### Friday 2019-05-17

* The run timed out before it finished, so I tried it again but with 20 hours instead of 10 hours on 4 cores.

### Saturday 2019-05-18

* The run once again provided 0 genes and I'm starting to panick about not being able to make the basic analyses in time.

## Week 21

### Monday 2019-05-20

* Decided to visit Lisa for guidance, and we had a long discussion that really didn't end in anything.
* She redirected us to Alejandro whom we had another long discussion with on how we could solve the 0 genes issue. He told us that our assembly was terrible (which is to be expected) and that it might cause the 0 genes issue. 
* He told us that if we could show that our assembly is bad by comparing it to the reference, we would be alloqed to use the reference in Maker instead, which might solve the issue. 
* Alejandro also suggested that we combined the genome guided annotation with protein guided. So I once again ran maker from scratch, now using both a reference genome and protein. 
* The problem with Augustus had supposedly happen before but Alejandro was not 100 % certain in how to solve it, so he redirected us to Ahmed. I contacted Ahmed about this and he came back with a possible solution. I have yet to try it. 

### Tuesday 2019-05-21

* Tried the fix Ahmed suggested but another problem occurred.

### Wednesday 2019-05-22 

* The new problem was fixed with Ahmed's help. I had apparentely copied the config directory from augustus wrongly. 
* The optimization seemed to work now, so I sent away a batch script and I currently wait for the resulut.
* Began reading up on the differential expression as well. I've decided to keep it as basic as possible by trying to determine what differentiates the fruit from the other samples. HtSeq seems to be the most straightforward software to use but I need to read up on Dseq2 as well. 
* Got back a result which said I had some 600 genes and different parameters. Last step was to run run maker one last time, providing the species arabidopsis to maker and changing the parameter `keep_preds=0` from 0 to 1. 

### Thursday 2019-05-23

* The new run with maker after augustus failed due to timeout, so I ran it again, this time with 20 h
* At the lab I had basically nothing to do as I was just waiting for my run to finsih, so I asked Alejandro I could use the ncbi annotation so that I could continue with differential expression. He said that it would be totally fine, as long as I could motivate why, show what attempts I had done and could prove that my annotation was really bad. 
* So I decided that due to my very limited time I would go with the NCBI annotation. I also downloaded the protein fasta sequences for scaffold 10 and ran it through EggNOG mapper in order to get an understanding of how what the proteins in our scaffold does.


