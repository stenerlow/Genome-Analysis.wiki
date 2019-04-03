# Project Plan Paper 5 - Oskar Stenerlöv
In this wiki you will find information about how I plan on pursuing my project. There are different sections dealing with different parts. These include goals of the project, description of the data worked with and how and with which software I plan to use in order to fulfill my goals. You will also find preliminary time allocation for each part, as well as how I plan on organizing my work. 
## Goals
Here you will find some goals that I strive to have achieved when the project is over
### Course goals
* Manage to create an assembly of a part of the Durian genome
* Annotate above assembly
* Use differential expression from different parts of the plant in order to determine which features are involved in characterizing the respective parts
* Become very familiarized with the software needed to complete the above mentioned goals


### Personal goals
* Get a better understanding of what it means of working as a bioinformatician
* Learn how to properly work with Git and through ssh
* Complete the analyses and other time limting steps within the time frame that I set up

## Type of sample
As the paper performed different types of analyses and different comaparisons, different samples were used for different data. For the purpose of the genome assembly, the sample that will be worked with is from the fruit stalk of the Durio zibethinus from the Musang King region. For the transcriptome assembly and diffrential expression samples from the leaf, root, stem and aril of Durio zibethinus from the Musang King region will be used. 
## Type of data
The research team that generated the reads used Pacbio to generate 18.3 million long PacBio reads from single-molecules. With the genome being very large and time available pretty scarce, only a subset of of those reads will be used. The team also generated Illumina reads using HiSeq 2500 which also will play a part in this project as it will be used to correct the assembly made with the PacBio reads. Similarly only a subset of the reads will be used.  

Lastly, for the transcriptome assembly and differential expression will be determined through RNA-seq data from the different parts of the plant; leaf, root, stem and aril. 

## Different analyses to be performed and accompanied (software)
* Genome assembly using PacBio reads (Canu)
* Correction of the assembly using Illumina reads (Pilon)
* Assessing the quality of the assembly (MUMerplot, BCFtools)
* Annotate the structure and functions of the genome (Maker2)
* Reads preprocessing: trimming + quality check, before and after (Trimmomatic, FastQC)
* Transcriptome assembly (Trinity)
* Analyze differential expression (HTseq)
* Biological interpretation of the results (Vizualization software, comparative measurements etc)
# Time frame
## Attention to checkpoints
## Plan for long running times

# Data management plan

| Analysis | Software | Estimated run-time | 
| -------- |----------| ------------------ |
| Reads quality control | FastQC | 5 min |
| Reads preprocessing | Trimmomatic | 10 min per file (2 cores) |
| Genome assembly | Canu | 17 h (4 cores) |
| Assembly correction | Pilon | 30 min (2 cores)|
| Assembly evaluation | MUMerplot + BCFtools| Some other line |
| Genome assembly | Canu | Some other line |
| Genome assembly | Canu | Some other line |

