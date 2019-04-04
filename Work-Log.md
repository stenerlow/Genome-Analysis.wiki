# April
## Week 14

<hr> 

### Thursday 2019-04-04
* Started of by creating soft links to all the raw data files to my project folder
* Cleared up some misunderstandings regarding which analyses we were supposed to run. We reached the conclusion that Canu will handle the quality control and trimming for the PacBio reads, we will have to do trimming of the Illumina reads and no trimming/quality control will be needed for the transcriptome reads-
* Read up some on Canu. Decided that reading on anything other than the default parameters would have to wait. I decided that the first runs would run on the default parameters and make modifications in runs of the future. 
* Before running a batch job, I tried running Canu on just one read from the scaffold. The runs seemed to finish but I received an error message saying that no plots could be created and that division by 0 was not allowed. i asked one of the TAs and we figured that it might have to do with the run only using one read. 
* Somewhat assured that the program would run smoothly I created a batch script called "canu_assembly_sbatch_script.sh" that can be found in my repository. The program queued my first job to perform the genome assembly of the PacBio raw_data.

<hr>