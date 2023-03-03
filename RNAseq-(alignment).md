# Overall Flow of the Pipeline

In general, this pipeline follows the flow of HISAT2 (alignment) > StringTie (normalized counts) or HTseq (raw counts) > DESeq2 (differential expression).

More detailed descriptions for each step can be found in their designated sections. The descriptions will be higher level, refer to the pipeline for a fully detailed view of running each step.

### 1.) [Software installation and environment setup](https://github.com/sclayton33/bioinformatics/wiki/RNAseq-(alignment)#list-of-programs)

Ensure that all necessary software is installed and working. Not all listed software will be necessary.

### 2.) [Reference genome, annotations, indexes](https://github.com/sclayton33/bioinformatics/wiki/RNAseq-(alignment)#reference-genome-and-annotations)

Obtain the necessary reference genome (.fa) and corresponding annotations (.gtf) file, described below. You will also need an index file, either pre-built or done yourself.

### 3.) [Creating index with HISAT2](https://github.com/sclayton33/bioinformatics/wiki/RNAseq-(alignment)#manually-build-index-with-hisat2)

If there are no pre-built indexes available for your reference genome, or you wish to built it yourself for whatever reason, that can be done.

### 4.) [Check strandedness](https://github.com/sclayton33/bioinformatics/wiki/RNAseq-(alignment)#check-strandedness)

Provides an empirical verification step of the strandedness of your reads.

### 5.) [Pre-alignment QC](https://github.com/sclayton33/bioinformatics/wiki/RNAseq-(alignment)#pre-alignment-qc)

Run fastqc and multiqc to assess quality of raw reads prior to alignment.

### 6.) [Remove adapters and trim](https://github.com/sclayton33/bioinformatics/wiki/RNAseq-(alignment)#remove-adapters-and-trim)

If necessary, trim adapters and a length ```n``` of bases from the beginning of the read.

### 7.) [Alignment with HISAT2](https://github.com/sclayton33/bioinformatics/wiki/RNAseq-(alignment)#alignment-with-hisat2)

Use HISAT2 to perform full (non-pseudo) alignment of the reads to your selected reference genome. Index is needed for this step.

### 8.) [Integrative Genomics Viewer (IGV)](https://github.com/sclayton33/bioinformatics/wiki/RNAseq-(alignment)#integrative-genomics-viewer-igv)

This step is optional, but useful for visualizing how all the reads align.

### 9.) [BAM read counting](https://github.com/sclayton33/bioinformatics/wiki/RNAseq-(alignment)#bam-read-counting)

I'm not yet sure how useful or necessary this step is. All it really seems to tell you is the base distribution, so GC%.

### 10.) [Post-alignment QC](https://github.com/sclayton33/bioinformatics/wiki/RNAseq-(alignment)#post-alignment-qc)

The same steps as the pre-alignment QC repeated after alignment.

### 11.) [Expression analysis](https://github.com/sclayton33/bioinformatics/wiki/RNAseq-(alignment)#expression-analysis)

This step with either generate normalized counts with StringTie or raw counts with HTseq.

### 12.) [Exploratory data analysis](https://github.com/sclayton33/bioinformatics/wiki/RNAseq-(alignment)#exploratory-data-analysis)

Includes clustering of some kind and PCA plot generation to visualize.

### 13.) [Differential expression (DE)](https://github.com/sclayton33/bioinformatics/wiki/RNAseq-(alignment)#differential-expression)

At the moment, the pipeline primarily uses Ballgown. But edgeR, DESeq2, limma and probably others can be used as well.

Starting at this step, it appears iDEP covers what comes next. 

### 14.) [DE visualization](https://github.com/sclayton33/bioinformatics/wiki/RNAseq-(alignment)#de-visualization)

This step also currently assumes Ballgown usage. But edgeR or another package might be better ultimately.

### 15.) [Batch correction](https://github.com/sclayton33/bioinformatics/wiki/RNAseq-(alignment)#batch-correction)

This step might be better placed before DE or even expression analysis, not sure yet. Need to refine this section of the pipeline as well.

### 16.) [Pathway analysis](https://github.com/sclayton33/bioinformatics/wiki/RNAseq-(alignment)#pathway-analysis)

Done using GAGE currently.

# List of Programs

This is meant to be an exhaustive list of the software that can be used in this pipeline, in no specific order. You can refer to [here](https://rnabio.org/module-00-setup/0000/10/01/Installation/) for some additional info. Some of these programs can be installed through your pacakge manager, depending on what distro you're using. Others you will either need to download a pre-compiled binary and execute yourself or build from source.

### Running programs

For programs that need to be downloaded, it is best to keep them all in the same location, ideally in your home folder (e.g. ```/home/user/bioinformatics/```). To run downloaded programs, you likely will need to prefix them with a dot-slash, assuming you are in the same directory as the program.

```
./program-name
```

### Environment

You will also need to setup an environment manager to install and run some programs, [Anaconda](https://www.anaconda.com/products/distribution) is recommended as it should also install jupyter lab which can be run with ```jupyter lab``` from a terminal. It is highly recommended to create an environment specifically for bioinformatics work, or even this pipeline. You can activate a conda environment from terminal with ```conda activate environment-name```. 

### Programs

It is best practice to make note of the specific versions you use in the pipeline. 

- [Samtools](https://www.htslib.org/)
    - [Github](https://github.com/samtools/samtools), [docs](https://www.htslib.org/doc/samtools.html), [SAM format specification](https://samtools.github.io/hts-specs/SAMv1.pdf), [Samtools github.io](https://samtools.github.io/)
- [bam-readcount](https://github.com/genome/bam-readcount)
- [HISAT2](https://daehwankimlab.github.io/hisat2/)
    - [docs](https://daehwankimlab.github.io/hisat2/manual/), [pre-built indexes](https://daehwankimlab.github.io/hisat2/download/)
- [StringTie](https://ccb.jhu.edu/software/stringtie/index.shtml?t=manual)
- [gffcompare](https://ccb.jhu.edu/software/stringtie/gffcompare.shtml)
    - [Github](https://github.com/gpertea/gffcompare)
- [htseq-count](https://htseq.readthedocs.io/en/master/install.html)
    - [Github](https://github.com/htseq/htseq)
    - Need conda env active
- [TopHat](https://ccb.jhu.edu/software/tophat/index.shtml)
    - TopHat is largely deprecated, it is only installed to use the ```gtf_to_fasta``` tool if you're using the pseudoalignment approach with kallisto.
- [kallisto](https://pachterlab.github.io/kallisto/)
    - [docs](https://pachterlab.github.io/kallisto/manual), [Github](https://github.com/pachterlab/kallisto)
- [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
    - [docs](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/)
- [MultiQC](https://multiqc.info/)
    - [docs](https://multiqc.info/docs/), [Github](https://www.github.com/ewels/MultiQC)
- [Picard](https://broadinstitute.github.io/picard/)
    - [Github](https://github.com/broadinstitute/picard), [docs](https://broadinstitute.github.io/picard/command-line-overview.html#Overview)
- [Flexbar](https://github.com/seqan/flexbar)
    - [docs](https://github.com/seqan/flexbar/wiki)
- [RegTools](https://github.com/griffithlab/regtools#regtools)
    - [docs](https://regtools.readthedocs.io/en/latest/)
- [RSeQC](https://rseqc.sourceforge.net/)
    - Install via pip3 in conda env
- [bedops](https://bedops.readthedocs.io/en/latest/)
    - [docs](https://bedops.readthedocs.io/en/latest/content/reference/set-operations/bedops.html)
- [gtfToGenePred](https://bioconda.github.io/recipes/ucsc-gtftogenepred/README.html)
- [genePredToBed](https://bioconda.github.io/recipes/ucsc-genepredtobed/README.html)
- [how_are_we_stranded_here](https://github.com/signalbash/how_are_we_stranded_here)
    - Install via pip3 in conda env
- [Cell Ranger](https://support.10xgenomics.com/single-cell-gene-expression/software/pipelines/latest/installation)
- [tabix](https://www.htslib.org/download/)
    - This seems to be a dependency of sammtools and bcftools, and is included with ```HTSlib```. Install that if needed.
- [BWA](https://bio-bwa.sourceforge.net/bwa.shtml)
    - [Github](https://github.com/lh3/bwa)
- [BCFtools](https://www.htslib.org/download/)
- [peddy](https://github.com/brentp/peddy)
    - Install via pip3 in conda env
- [slivar](https://github.com/brentp/slivar)
- [STRling](https://strling.readthedocs.io/en/latest/index.html)
    - [Github](https://github.com/quinlan-lab/STRling)
- [freebayes](https://github.com/freebayes/freebayes)
- [IGV](https://igv.org/)
- [Salmon](https://github.com/COMBINE-lab/salmon)
    - [docs](https://salmon.readthedocs.io/en/latest/salmon.html)
- [BamQC](https://github.com/s-andrews/BamQC)

### R libraries

If needed, install the latest verions of [R](http://www.r-project.org/).

- [devtools](https://cran.r-project.org/web/packages/devtools/index.html)
- [dplyr](https://cran.r-project.org/web/packages/dplyr/index.html)
- [gplots](https://cran.r-project.org/web/packages/gplots/index.html)
- [ggplot2](https://ggplot2.tidyverse.org/)
- [UpSetR](https://cran.r-project.org/web/packages/UpSetR/index.html)

You should be able to install all of the needed libs by starting an R session in a terminal by typing ```R``` and executing 
```
install.packages(c("devtools","dplyr","gplots","ggplot2","UpSetR"),repos="http://cran.us.r-project.org")
```

### Bioconductor libraries

If needed, install [Bioconductor](https://www.bioconductor.org/) by starting an R session in a terminal by typing ```R``` and executing
```
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install(version = "X.XX")
```
replacing ```X.XX``` with the current version of Bioconductor.

- [genefilter](https://bioconductor.org/packages/release/bioc/html/genefilter.html)
- [ballgown](http://bioconductor.org/packages/release/bioc/html/ballgown.html)
- [edgeR](http://www.bioconductor.org/packages/release/bioc/html/edgeR.html)
- [GenomicRanges](http://bioconductor.org/packages/release/bioc/html/GenomicRanges.html)
- [rhdf5](https://www.bioconductor.org/packages/release/bioc/html/rhdf5.html)
- [biomaRt](https://bioconductor.org/packages/release/bioc/html/biomaRt.html)
- [sva](https://www.bioconductor.org/packages/release/bioc/html/sva.html)
- [GAGE](https://bioconductor.org/packages/release/bioc/html/gage.html)
- [DESeq2](https://master.bioconductor.org/packages/release/bioc/html/DESeq2.html)

### Sleuth (R lib from source)

[Source](https://pachterlab.github.io/sleuth/download). Install with
```
devtools::install_github("pachterlab/sleuth")
```

# Reference Genome and Annotations

You will need a reference genome (.fa) for your species of interest and the corresponding annotations file (.gtf). These **MUST** be from the **same source** and correspond with the **same version** of reference genome in order to work properly. I.e., GRCm38.102 reference genome must also have an annotation file built for GRCm38.102, and these should be obtained from the same source.

- Probably the two most common sources are [Ensembl](https://useast.ensembl.org/index.html) and [UCSC](https://hgdownload.soe.ucsc.edu/downloads.html). Others include [1000 Genomes](https://www.internationalgenome.org/) and [NCBI Reference](https://www.ncbi.nlm.nih.gov/data-hub/genome/). NCBI is rarely used directly.

Ensembl is probably the easiest to use with this pipeline.

You will need an index for the reference genome as well. HISAT2 provides pre-built indexes for some species and reference versions. HISAT2 can also generate an index, but this typically requires at least 160 GB of RAM.

# Manually build index with HISAT2

**WARNING** This step will use a lot of RAM and will fail if you have less than 160 GB. 

It is much easier and faster, if possible, to download a pre-built index provided by the HISAT2 devs at [their website](https://daehwankimlab.github.io/hisat2/download/). However, not all reference genomes have a pre-built index available. In that case, you will need to make one yourself. If you don't have enough RAM available in your current computer, you can use an instance in GCP, AWS, Digital Ocean, etc.

It is recommended to have the HISAT2 repo cloned locally for the building. You will need two Python files from the repo, ```hisat2_extract_splice_sites.py``` and ```hisat2_extract_exons.py```. You will also need to know the location of your reference genome .fa file and .gtf annotations file. 

First, change to the HISAT2 directory. Alternatively, point to the full path in the command.

```
cd /home/user/bioinformatics/hisat2
```

Extract splice sites from the reference annotations.

```
./hisat2_extract_splice_sites.py /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.gtf > /home/user/bioinformatics/reference_genomes/GRCm39/splicesites.tsv
```

Extract exons from the reference annotations.

```
./hisat2_extract_exons.py /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.gtf > ~/bioinformatics/reference_genomes/GRCm39/exons.tsv
```

Use the ```exons.tsv``` and ```splicesites.tsv``` to build the HISAT2 index files.

- ```-p``` Number of threads to use.
- ```--ss``` Path to the splicesites.tsv file.
- ```--exon``` Path to the exons.tsv file.
- The output in the last section of the command should be the same name as the reference genome minus the .fa. HISAT2 will add .X.ht2 as a suffix, the ```X``` being a number.

```
hisat2-build /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.dna.primary_assembly.fa -p 24 --ss /home/user/bioinformatics/reference_genomes/GRCm39/splicesites.tsv --exon /home/user/bioinformatics/reference_genomes/GRCm39/exons.tsv /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.dna.primary_assembly
```

# Check strandedness

This step is not required and you should already know the strandedness of your data. But due to differences in usage of RNA-seq library construction kits, it is highly recommended to empirically verify strandedness using the below method.

### Preparing files

If this section has already been done, you can skip it. 

Convert the reference annotations .gtf to .genePred. 

Change to location of gtfToGenePred, ```cd /home/user/bioinformatics/gtfToGenePred```. Provide the location of the gtf file and name the .genePred file the same as the .gtf.

```
./gtfToGenePred /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.gtf /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.genePred
```

Convert .genePred to .bed12.

Change to the location of genePredToBed, ```cd /home/user/bioinformatics/genePredToBed```. Provide the location of the .genePred file and name the .bed12 file the same.

```
./genePredToBed /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.genePred /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.bed12
```

Use bedtools to create fasta index from .gtf annotations file.

- ```-fi``` Path to reference genome fasta .fa file.
- ```-bed``` Path to .bed12 file.
- ```-s```
- ```-split```
- ```-name```
- ```-fo``` Fasta output file. Name as ```reference_genome.transcripts.fa```.

```
bedtools getfasta -fi /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.dna.primary_assembly.fa -bed /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.bed12 -s -split -name -fo /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.dna.primary_assembly.transcripts.fa
```

Clean up the header lines of the transcript file. Change file paths accordingly.

```
cat /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.dna.primary_assembly.transcripts.fa | perl -ne 'if($_ =~/^\>\S+\:\:(ERCC\-\d+)\:.*/){print ">$1\n"}elsif ($_ =~/^\>(\S+)\:\:.*/){print ">$1\n"}else{print $_}' > /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.dna.primary_assembly.transcripts.clean.fa
```

Add in transcript_id field to .gtf file. Change file paths accordingly.

```
awk '{ if ($0 ~ "transcript_id") print $0; else print $0" transcript_id \"\";"; }' /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.gtf > /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109_tidy.gtf
```

### Determine the strandedness

Activate the environment where ```check_strandedness``` is installed.

```
conda activate bioinformatics
```

Change to project directory.

```
cd /home/user/bioinformatics/Project
```

Run the check_strandedness command.

- ```--gtf``` Path to the tidy .gtf file.
- ```--transcripts``` Path to the cleaned transcripts reference genome .fa file.
- ```--reads_1``` Path to read 1.
- ```--reads_2``` Path to read 2.

```
check_strandedness --gtf /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109_tidy.gtf --transcripts /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.dna.primary_assembly.transcripts.clean.fa --reads_1 /home/user/bioinformatics/Project/Control_1.read1.fastq.gz --reads_2 /home/user/bioinformatics/Project/Control_1.read2.fastq.gz
```

The output will be in the terminal. It should say what the strandedness likely is on the last line, something like ```Data is likely RF/fr-firststrand```. This is the strandedness and you will need it to set other strand settings accordingly in downstream programs. More info on strandedness can be found [here](https://rnabio.org/module-09-appendix/0009/12/01/StrandSettings/).

# Pre-alignment QC

It is best practice to run some quality checking (QC) before you even start processing the reads data.

### Fastqc

Change to project directory, which is where the raw reads in .fastq format should be.

```
cd /home/user/bioinformatics/Project
```

Run the fastqc command on all .fastq.gz files in the directory. It will output an HTML file for each read in the same directory that contains a full report of the quality measures. You can [BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi) the over-represented sequences to try determining a source organism.

- ```-t``` Number of threads to use.

```
fastqc -t 24 *.fastq.qz
```

### multiQC

In the same directory where the raw fastq files and fastqc reports are, run multiqc. The ```.``` is needed, is tell the program to look in the current directory.

```
multiqc .
```

Move all the fastq reports to their own folder so they don't pollute the main project folder.

```
mkdir fastqc && mv *fastqc* fastqc
```

I also have a bash script written for this that automates the process and adds timestamps, ```pre-alignment_QC.sh```. It is better to just use that instead. Change the "user defined" options in the file.

# Remove adapters and trim

### Download .fa files with adapter sequences for your platform.

The file you need will vary, but Illumina is a common platform. It can be downloaded with the following command:

```
wget http://genomedata.org/rnaseq-tutorial/illumina_multiplex.fa
```

It is easiest to store it in the reference genome directory. 

Change to project directory, then make a directory for the trimmed reads: ```mkdir trimmed```.

### Use flexbar to remove adapter sequences and trim reads. 

Different flags are shown below.

- ```--adapter-min-overlap 7``` requires a minimum of 7 bases to match the adapter
- ```--adapter-trim-end RIGHT``` uses a trimming strategy to remove the adapter from the 3 prime or RIGHT end of the read
- ```--max-uncalled 300``` allows as many as 300 uncalled or N bases (MiSeq read lengths can be 300bp)
- ```--min-read-length``` the minimum read length allowed after trimming is 25bp.
- ```--threads 24``` use 24 threads
- ```--zip-output GZ``` the input FASTQ files are gzipped so we will output gzipped FASTQ to save space.
- ```--adapters``` define the path to the adapter FASTA file to trim
- ```--reads``` define the path to the read 1 FASTQ file of reads
- ```--reads2``` define the path to the read 2 FASTQ file of reads
- ```--target``` a base path for the output files. The program will output _1.fastq.gz and _2.fastq.gz, for read 1 and read 2 respectively.
- ```--pre-trim-left``` trim a fixed number of bases at left read end. For example, to trim 5 bases at the left side of reads: --pre-trim-left 5
- ```--pre-trim-right``` trim a fixed number of bases at right read end. For example, to trim 5 bases at the right side of reads: --pre-trim-right 5
- ```--pre-trim-phred``` trim based on phred quality value to deal with higher error rates towards the end of reads. For example, to trim the 3 prime end until quality offset value 30 or higher is reached, specify: --pre-trim-phred 30.

Typically we will trim 13 bases to the left, where there tends to be inconsistency in the base distribution. You can visualize this in the FastQC reports for each read. You can look at them to better adjust the number of based to trim and if you trim from the left or the right.

First you will need to export the library path environment or add it to your PATH.

```
export LD_LIBRARY_PATH=/home/user/bioinformatics/flexbar-3.5.0-linux:$LD_LIBRARY_PATH
```
An example command is shown below:

```
/home/user/bioinformatics/flexbar-3.5.0-linux/flexbar --adapter-min-overlap 7 --adapter-trim-end RIGHT --adapters /home/user/bioinformatics/reference_genomes/GRCm38/illumina_multiplex.fa --pre-trim-left 13 --max-uncalled 300 --min-read-length 25 --threads 24 --zip-output GZ --reads /home/user/bioinformatics/Project/Control_1.read1.fastq.gz --reads2 /home/user/bioinformatics/Project/Control_1.read2.fastq.gz --target /home/user/bioinformatics/Paper_2023/trimmed/Control_1
```

### FastQC & MultiQC

Perform these QC steps again to evaluate the effects of trimming the reads.

In the directory where the trimmed reads are:

```
cd /home/user/bioinformatics/Project/trimmed
```

```
fastqc -t 24 *.fastq.gz && multiqc .
```
Clean up the directory by moving the reports into their own folder:

```
mkdir fastqc && mv *fastqc* fastqc
```

# Alignment with HISAT2

For more details on HISAT2, refer to the [manual on Github](http://daehwankimlab.github.io/hisat2/manual/). In short, HISAT2 will align your reads to the reference genome, matching them to their gene of origin.

The outputs after running HISAT2 will be a SAM file for each data set.

Options for HISAT2 include:

- ```-p 24``` tells HISAT2 to use 24 threads for bowtie alignments.
- ```--rna-strandness``` specifies strandness of RNAseq library. Can be ```R or RF```, ```F or FR```, or not included for unstranded data. Refer [here](https://rnabio.org/module-09-appendix/0009/12/01/StrandSettings/) for list of settings.
- ```--rg-id $ID``` specifies a read group ID that is a unique identifier.
- ```--rg SM:$SAMPLE_NAME``` specifies a read group sample name. This together with rg-id will allow you to determine which reads came from which sample in the merged bam later on.
- ```--rg LB:$LIBRARY_NAME``` specifies a read group library name. This together with rg-id will allow you to determine which reads came from which library in the merged bam later on.
- ```--rg PL:ILLUMINA``` specifies a read group sequencing platform.
- ```--rg PU:$PLATFORM_UNIT``` specifies a read group sequencing platform unit. Typically this consists of FLOWCELL-BARCODE.LANE
- ```--dta``` Reports alignments tailored for transcript assemblers.
- ```-x /path/to/hisat2/index``` The HISAT2 index filename prefix (minus the trailing .X.ht2) built earlier including splice sites and exons.
- ```-1 /path/to/read1.fastq.gz``` The read 1 FASTQ file, optionally gzip(.gz) or bzip2(.bz2) compressed.
- ```-2 /path/to/read2.fastq.gz``` The read 2 FASTQ file, optionally gzip(.gz) or bzip2(.bz2) compressed.
- ```-U /path/to/unstranded.fastq.gz``` If data is unstranded, provide link to FASTQ or .gz version here.
- ```-S /path/to/output.sam``` The output SAM format text file of alignments.
   
Create an alignment folder for the outputs.

```
cd /home/user/bioinformatics/Project && mkdir -p alignments && cd alignments
```
Run HISAT2 using the **trimmed** reads. An example command is below.

```
hisat2 -p 24 --rg-id Control_1 --rg SM:Control --rg LB:Control_Lib --rg PL:ILLUMINA -x /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.dna.primary_assembly --rna-strandness RF --dta -1 /home/user/bioinformatics/Projects/trimmed/Control_1.read1.fastq.gz -2 /home/user/bioinformatics/Projects/trimmed/Control_1.read2.fastq.gz -S /home/user/bioinformatics/Projects/trimmed/Control_1.sam
```
### Convert SAM files to BAM files

- ```-@ 24``` is the number of threads to use.

```
cd /home/user/bioinformatics/Project/alignments
```
Run samtools sort on the SAM files to produce position sorted BAM files.

```
samtools sort -@ 24 -o Control_1.bam Control_1.sam
```
The SAM files are very large and will take up hundreds of gigs, so run ```rm -f *.sam``` in the alignments directory after **ALL** SAM files are converted.

### Merge all BAM files with Picard

Other tools such as ```samtools merge``` and ```bamtools merge``` can also achieve this. 

Picard will take multiple ```-INPUT``` flags, one for each BAM file to merge. You will need to run one command for each group of sample reads (i.e., control, experimental).

```
java -Xmx2g -jar /home/user/bioinformatics/picard.jar MergeSamFiles -OUTPUT /home/user/bioinformatics/Project/alignments/CONTROL.bam -INPUT /home/user/bioinformatics/Project/alignments/Control_1.bam -INPUT /home/user/bioinformatics/Project/alignments/Control_2.bam -INPUT /home/user/bioinformatics/Project/alignments/Control_3.bam -INPUT /home/user/bioinformatics/Project/alignments/Control_4.bam
```

# Integrative Genomics Viewer (IGV)

This section is not strictly necessary for the overall processing of your RNA-seq data, but is useful for visualizing the aligned reads. The long version of the tutorial can be found [here](https://rnabio.org/assets/module_2/IGV_Tutorial_Long_BroadInstitute.pdf).

### Index BAM files

Before you can view the alignments in IGV, each BAM file needs to be indexed. You can change to the alignments directory and index all the BAM files with one command. Index all of them as they will be needed for RSeQC.

```
cd /home/user/bioinformatics/Project/alignments
```

```
find *.bam -exec echo samtools index {} \; | sh
```
### Run IGV

IGV can be ran from any location via command line by just providing the directory.

```
/home/user/bioinformatics/IGV_Linux_2.15.4/igv.sh
```
Load in the BAM files of interest, such as the merged BAM files. Make sure to use the same reference genome version as alignment.

# BAM read counting

This step is also not strictly necessary, but usage is described for reference. [Python tutorial for bam-readcount](https://github.com/genome/bam-readcount/tree/master/tutorial).

Make a new directory for the readcounts.

```
cd /home/user/bioinformatics/Project/alignments
```

```
mkdir bam_readcount && cd bam_readcount
```

Create a faidx index for use with samtools mpileup. The below command will create the .fai file in the same dir as the .fa file.

```
samtools faidx /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.dna.primary_assembly.fa
```

Run mpileup on a region of interest (ROI). Include the path to each merged BAM file.

- ```-f``` path to reference genome fasta file.
- ```-r``` region of interest in the format ```chr:start-end```.

```
samtools mpileup -f /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.dna.primary_assembly.fa -r 5:51452249-52118058 /home/user/bioinformatics/Project/alignments/CONTROL.bam /home/user/bioinformatics/Project/alignments/PDX.bam
```
The output will only exist in the terminal. As per the tutorial, "Each line consists of chromosome, 1-based coordinate, reference base, the number of reads covering the site, read bases and base qualities. At the read base column, a dot stands for a match to the reference base on the forward strand, a comma for a match on the reverse strand, ```ACGTN``` for a mismatch on the forward strand and ```acgtn``` for a mismatch on the reverse strand. A pattern ```\+[0-9]+[ACGTNacgtn]+``` indicates there is an insertion between this reference position and the next reference position. The length of the insertion is given by the integer in the pattern, followed by the inserted sequence. [mpileup docs](http://samtools.sourceforge.net/mpileup.shtml).

In the ```bam_readcount``` directory, create a bed file with the variant position on the desired chromosome. The sequence below corresponds to PPARGC1A.

```
echo "5 51452249 52118058" > snvs.bed
```

Now we can run ```bam-readcount``` on each BAM file, one command for each.

- ```-l``` path to .bed file with ROI.
- ```-f``` path to reference genome fasta file.

```
/home/user/bioinformatics/bam-readcount/build/bin/bam-readcount -l /home/user/bioinformatics/Project/alignments/bam_readcount/snvs.bed -f /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.dna.primary_assembly.fa /home/user/bioinformatics/Project/alignments/CONTROL.bam 2>/dev/null 1>/home/user/bioinformatics/Projects/alignments/bam_readcount/CONTROL_bam-readcounts.txt
```
You can pipe the readcounts file to a perl script to parse the read counts for each base.

```perl
cat /home/user/bioinformatics/Projects/alignments/bam_readcount/CONTROL_bam-readcounts.txt | perl -ne '
    @data = split("\t", $_);
    $Acount += (split(":", $data[5]))[1];
    $Ccount += (split(":", $data[6]))[1];
    $Gcount += (split(":", $data[7]))[1];
    $Tcount += (split(":", $data[8]))[1];
    END {
        print "CONTROL Counts\tA: $Acount\tC: $Ccount\tT: $Tcount\tG: $Gcount\n";
    }
'
```
The output should look something like below.

```
CONTROL Counts  A: 233390       C: 164461       T: 239539       G: 168491
```

# Post-alignment QC

Use samtools to view the format of the alignment bam files.

```
samtools view /home/user/bioinformatics/Project/alignments/CONTROL.bam | head | column -t | less -S
```

You can add additional filtering flags to the samtools command. [This useful guide explains all of them](https://broadinstitute.github.io/picard/explain-flags.html). ```-f``` are required flags and ```-F``` are filtering flags.

Look for alignments that are only for 'PCR or optical duplicates'.

```
samtools view -f 1024 /home/user/bioinformatics/Project/alignments/CONTROL.bam | head
```

Output: it should be nothing since there likely are no alignments for 'PCR or optical duplicates'.

The command ```samtools flagstat``` can provide a summary of the alignments.

```
mkdir -p /home/user/bioinformatics/Projects/alignments/flagstat
```

```
cd /home/user/bioinformatics/Projects/alignments
```

You can create a flagstat file for each BAM file in one command.

```
find *.bam -exec echo samtools flagstat {} \> flagstat/{}.flagstat \; | sh
```
### FastQC on BAM files

From your alignment directory (where the bam files are).

```
mkdir /home/user/bioinformatics/Project/alignments/fastqc
```

```
cd /home/user/bioinformatics/Project/alignments
```

```
fastqc -t 24 *.bam
```

Clean up the current directory and move the reports into the fastqc folder.

```
mv *fastqc* fastqc
```

### Picard

Using Picard we can generate metrics and figures that express the quality of our RNA-seq data.

#### Preparation for CollectRnaSeqMetrics

This step should only need to be done once per reference genome, so you can skip this section if it has been done.

We first need to create input files for Picard based on the reference genome so it can properly run the function CollectRnaSeqMetrics.

```
java -jar /home/user/bioinformatics/picard.jar CreateSequenceDictionary -R /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.dna.primary_assembly.fa -O /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.dna.primary_assembly.dict
```

Create a bed file of the location of ribosomal sequences in our reference (first extract from the .gtf then convert to .bed). Note that here we pull all the "rrna" transcripts from the .gtf.

```
grep --color=none -i -P "rrna" /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.gtf > /home/user/bioinformatics/reference_genomes/GRCm39/ref_ribosome.gtf
```

Note: ```gff2bed``` is part of BEDOPS. Run the script directly from the bedops/bin folder. You may need to add the /bin folder to your path variable ```export PATH="$PATH:/home/user/bioinformatics/bedops_linux_x86_64-v2.4.40/bin"```, otherwise convert2bed may not be found.

```
cd /home/user/bioinformatics/bedops_linux_x86_64-v2.4.40/bin
```

```
gff2bed < /home/user/bioinformatics/reference_genomes/GRCm39/ref_ribosome.gtf > /home/user/bioinformatics/reference_genomes/GRCm39/ref_ribosome.bed
```

Create interval list file to identify the location of the ribosomal sequences in the reference

```
java -jar /home/user/bioinformatics/picard.jar BedToIntervalList -I /home/user/bioinformatics/reference_genomes/GRCm39/ref_ribosome.bed -O /home/user/bioinformatics/reference_genomes/GRCm39/ref_ribosome.interval_list -SD //home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.dna.primary_assembly.dict
```

Create genePred file for the reference transcriptome. No it's not a typo, gtfToGenePred is the name of the binary.

```
/home/user/bioinformatics/gtfToGenePred/gtfToGenePred -genePredExt /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.gtf /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.ref_flat.txt
```

Reformat the genePred file.

```
cat /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.ref_flat.txt | awk '{print $12"\t"$0}' | cut -d$'\t' -f1-11 > /home/user/bioinformatics/reference_genomes/GRCm39/tmp.txt
```

```
mv /home/user/bioinformatics/reference_genomes/GRCm39/tmp.txt /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.ref_flat.txt
```
#### Run CollectRnaSeqMetrics

Go to the directory with your alignments.

```
cd /home/user/bioinformatics/Projects/alignments && mkdir picard
```
Run CollectRnaSeqMetrics on every BAM file.

- ```REF_FLAT``` path to .ref_flat.txt file created above.
- ```STRAND``` set this accordingly based on the strandedness of your data. RF/fr-firststrand stranded (dUTP) = ```SECOND_READ_TRANSCRIPTION_STRAND```, FR/fr-secondstrand stranded (Ligation) = ```FIRST_READ_TRANSCRIPTION_STRAND```, Unstranded = ```NONE```.
- ```RIBOSOMAL_INTERVALS``` path to ribosomal interval list file created above.

```
find *.bam -exec echo java -jar /home/user/bioinformatics/picard.jar CollectRnaSeqMetrics I={} O=picard/{}.RNA_Metrics REF_FLAT=/home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.ref_flat.txt STRAND=NONE RIBOSOMAL_INTERVALS=/home/user/bioinformatics/reference_genomes/GRCm38/ref_ribosome.interval_list \; | sh
```
### RSeQC

Another tool for generating RNA-seq QC reports.

You will need
- aligned bam files
- index file for each bam file (this is why you index all of them in the IGV step)
- transcript bed file (in bed12 format)

The next two steps have likely already been done, skip if so.

Convert the reference .gtf to genePred.

```
gtfToGenePred /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.gtf /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.genePred
```
Convert the genePred to bed12.

```
genePredToBed /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.genePred /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.bed12
```
### geneBody_coverage.py

Go back to the alignment directory. Make sure the bioinformatics env is active, ```conda activate bioinformatics```. One command will be needed for each group.

```
cd /home/user/bioinformatics/Projects/alignments && mkdir rseqc
```
- ```-i``` input BAM file names, comma separated. Doesn't always work, try passing directory to .txt file with path to each BAM file on each line.
- ```-r``` path to .bed12 file.
- ```-o``` assumes current directory where ```rseqc``` folder is located, then name of group.

```
geneBody_coverage.py -i Control_1.bam, Control_2.bam, Control_3.bam, Control_4.bam -r /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.bed12 -o rseqc/CONTROL
```
### Other functions

The following commands should also be run from the alignment directory.

```
cd /home/user/bioinformatics/Project/alignments
```

```
find *.bam -exec echo inner_distance.py -i {} -r /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.bed12 -o rseqc/{} \; | sh
```

```
find *.bam -exec echo junction_annotation.py -i {} -r /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.bed12 -o rseqc/{} \; | sh
```

```
find *.bam -exec echo junction_saturation.py -i {} -r /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.bed12 -o rseqc/{} \; | sh
```

```
find *.bam -exec echo read_distribution.py -i {} -r /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.bed12 \> rseqc/{}.read_dist.txt \; | sh
```

```
find *.bam -exec echo RNA_fragment_size.py -i {} -r /home/user/bioinformatics/reference_genomes/GRCm39/Mus_musculus.GRCm39.109.bed12 \> rseqc/{}.frag_size.txt \; | sh
```

```
find *.bam -exec echo bam_stat.py -i {} \> {}.bam_stat.txt \; | sh
```

```
rm -f log.txt
```

### MultiQC

Now we will compile a multiQC report from all of the QC done above.

In the alignment directory 

```
cd /home/user/bioinformatics/Project/alignments
```

```
multiqc ./
```

# Expression analysis

### BamQC

Before generating counts, especially raw counts, it is useful to perform some QC on the aligned BAM files produced by HISAT2. This will let us better examine the quality of our alignments and set a reasonable quality filter value in the ```--minaqual``` flag for HTSeq-count.

This is done using the [BamQC](https://github.com/s-andrews/BamQC) program. After compiling the program, you can generate a report for your BAM file using the following command:

```
./bamqc --gff annotations.gtf sample.bam
```

You can list multiple BAM files in one command. It will save the report to the same directory as your BAM file.

Of particular interest is the "Mapping Quality Distribution" section, as it will show the spread of the MAPQ quality values generated by HISAT2. Which should range from 0 to 60. A value closer to 60 means a higher quality alignment.

### Generating normalized counts

### Generating raw counts with HTSeq-count

The raw counts can be generated using HTSeq-count using either the SAM or BAM file. This pipeline uses a position sorted BAM file as input.

Explanation of flags used. [Relevant docs](https://htseq.readthedocs.io/en/master/htseqcount.html)

- ```--format``` specify the input file format one of BAM or SAM. Since we have BAM format files, select ‘bam’ for this option.
- ```--order``` Define expected sort order of the input file. We set this to ```pos``` since we are using a position sorted BAM file.
- ```--mode``` How to deal with reads that overlap more than one feature. There are 3 options, ```union```, ```intersection-strict```, and ```intersection-nonempty```. The docs and others ([1](https://wikis.utexas.edu/display/bioiteam/Gene+Counting)) recommend using union, but the RNAbio.org site and [here](https://www.biostars.org/p/313712/) recommends using intersection-strict.
- ```stranded``` Specify the type of strand. Options are no/yes/reverse. Paired-end dUTP sequencing method will be reverse. Refer [here](https://rnabio.org/module-09-appendix/0009/12/01/StrandSettings/) for a table that outlines strand settings for many programs.
- ```--minaqual, -a <minaqual>``` Skip reads with alignment quality of less than the given value. Default is 10. The MAPQ value present in column 5 depends on the alignment software used. For now, I am using 1 as it is what RNAbio.org uses with HISAT2 as the aligner.
- ```--type``` Specifies the feature type (3rd column in GFF file) to be used. (default, suitable for RNA-Seq and Ensembl GTF files: exon)
- ```--idattr``` The feature ID used to identify the counts in the output table. The default, suitable for RNA-SEq and Ensembl GTF files, is gene_id.
- ```-n``` Number of threads to use. Each file uses 1 thread. Probably won't help in this case as only 1 file is passed in each command.

Example command:
```
htseq-count --format bam --order pos --mode intersection-strict --stranded reverse --minaqual 1 --type exon --idattr gene_id /home/user/bioinformatics/BP_PRJNA496042/alignments/Control_1.bam /home/user/bioinformatics/reference_genomes/GRCm38/Mus_musculus.GRCm38.102.gtf > /home/user/bioinformatics/BP_PRJNA496042/alignments/expression/htseq_counts/Control_1_gene.tsv
```

There seems to be a fair amount of inconsistency around how different aligners (this pipeline uses HISAT2 currently) actually generate the MAPQ values for each alignment. This is an important consideration for this step because setting the ```--minaqual``` flag to a value that is too strict or lenient can lead to improper interpretation of results. This [site](https://sequencing.qcfail.com/articles/mapq-values-are-really-useful-but-their-implementation-is-a-mess/) offers some insight on what setting could be a starting point for ```--minaqual```, that being 40. But, performing QC and visualization of the MAPQ value distribution in the BAM files is best to identify a cutoff that would exclude the low quality reads and include most of the high quality reads.

# Exploratory data analysis

### Hierarchical clustering

### K-means clustering

### Principal component analysis

# Differential expression

# DE visualization

# Batch correction

# Pathway analysis