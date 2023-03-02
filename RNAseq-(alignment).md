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
./hisat2_extract_splice_sites.py ~/bioinformatics/reference_genomes/GRCm38/Mus_musculus.GRCm38.102.gtf > ~/bioinformatics/reference_genomes/GRCm38/splicesites.tsv
```

Extract exons from the reference annotations.

```
./hisat2_extract_exons.py ~/bioinformatics/reference_genomes/GRCm38/Mus_musculus.GRCm38.102.gtf > ~/bioinformatics/reference_genomes/GRCm38/exons.tsv
```

Use the ```exons.tsv``` and ```splicesites.tsv``` to build the HISAT2 index files.

- ```-p``` Number of threads to use.
- ```--ss``` Path to the splicesites.tsv file.
- ```--exon``` Path to the exons.tsv file.
- The output in the last section of the command should be the same name as the reference genome minus the .fa. HISAT2 will add .X.ht2 as a suffix, the ```X``` being a number.

```
hisat2-build ~/bioinformatics/reference_genomes/GRCm38/Mus_musculus.GRCm38.dna.primary_assembly.fa -p 24 --ss ~/bioinformatics/reference_genomes/GRCm38/splicesites.tsv --exon ~/bioinformatics/reference_genomes/GRCm38/exons.tsv ~/bioinformatics/reference_genomes/GRCm38/Mus_musculus.GRCm38.dna.primary_assembly
```

# Check strandedness

This step is not required and you should already know the strandedness of your data. But due to differences in usage of RNA-seq library construction kits, it is highly recommended to empirically verify strandedness using the below method.

### Preparing files

If this section has already been done, you can skip it. 

Convert the reference annotations .gtf to .genePred. 

Change to location of gtfToGenePred, ```cd /home/user/bioinformatics/gtfToGenePred```. Provide the location of the gtf file and name the .genePred file the same as the .gtf.

```
./gtfToGenePred /home/user/bioinformatics/reference_genomes/GRCm38/Mus_musculus.GRCm38.102.gtf /home/user/bioinformatics/reference_genomes/GRCm38/Mus_musculus.GRCm38.102.genePred
```

Convert .genePred to .bed12.

Change to location of genePredToBed, ```cd /home/user/bioinformatics/genePredToBed```. Provide the location of the .genePred file and name the .bed12 file the same.

```
./genePredToBed /home/user/bioinformatics/reference_genomes/GRCm38/Mus_musculus.GRCm38.102.genePred /home/user/bioinformatics/reference_genomes/GRCm38/Mus_musculus.GRCm38.102.bed12
```

Use bedtools to create fasta index from .gtf annotations file.

- ```-fi``` Path to reference genome fasta .fa file.
- ```-bed``` Path to .bed12 file.
- ```-s```
- ```-split```
- ```-name```
- ```-fo``` Fasta output file. Name as ```reference_genome.transcripts.fa```.

```
bedtools getfasta -fi /home/user/bioinformatics/reference_genomes/GRCm38/Mus_musculus.GRCm38.dna.primary_assembly.fa -bed /home/user/bioinformatics/reference_genomes/GRCm38/Mus_musculus.GRCm38.102.bed12 -s -split -name -fo /home/user/bioinformatics/reference_genomes/GRCm38/Mus_musculus.GRCm38.dna.primary_assembly.transcripts.fa
```

Clean up the header lines of the transcript file. Change file paths accordingly.

```
cat /home/user/bioinformatics/reference_genomes/GRCm38/Mus_musculus.GRCm38.dna.primary_assembly.transcripts.fa | perl -ne 'if($_ =~/^\>\S+\:\:(ERCC\-\d+)\:.*/){print ">$1\n"}elsif ($_ =~/^\>(\S+)\:\:.*/){print ">$1\n"}else{print $_}' > /home/user/bioinformatics/reference_genomes/GRCm38/Mus_musculus.GRCm38.dna.primary_assembly.transcripts.clean.fa
```

Add in transcript_id field to .gtf file. Change file paths accordingly.

```
awk '{ if ($0 ~ "transcript_id") print $0; else print $0" transcript_id \"\";"; }' /home/user/bioinformatics/reference_genomes/GRCm38/Mus_musculus.GRCm38.102.gtf > /home/user/bioinformatics/reference_genomes/GRCm38/Mus_musculus.GRCm38.102_tidy.gtf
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
check_strandedness --gtf /home/user/bioinformatics/reference_genomes/GRCm38/Mus_musculus.GRCm38.102_tidy.gtf --transcripts /home/user/bioinformatics/reference_genomes/GRCm38/Mus_musculus.GRCm38.dna.primary_assembly.transcripts.clean.fa --reads_1 /home/user/bioinformatics/PyMT_Paper_2023/Pistilli_P11B_FC1_S1_L001_R1_001.fastq.gz --reads_2 /home/user/bioinformatics/PyMT_Paper_2023/Pistilli_P11B_FC1_S1_L001_R2_001.fastq.gz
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
/home/user/bioinformatics/flexbar-3.5.0-linux/flexbar --adapter-min-overlap 7 --adapter-trim-end RIGHT --adapters /home/user/bioinformatics/reference_genomes/GRCm38/illumina_multiplex.fa --pre-trim-left 13 --max-uncalled 300 --min-read-length 25 --threads 24 --zip-output GZ --reads /home/user/bioinformatics/Paper_2023/FC1_001.read1.fastq.gz --reads2 /home/user/bioinformatics/Paper_2023/FC1_001.read2.fastq.gz --target /home/user/bioinformatics/Paper_2023/trimmed/FC1_001
```

### FastQC & MultiQC

Perform these QC steps again to evaluate the effects of trimming the reads.

In the directory where the trimmed reads are:

```
fastqc -t 24 *.fastq.gz && multiqc .
```
Clean up the directory by moving the reports into their own folder:

```
mkdir fastqc && mv *fastqc* fastqc
```

# Alignment with HISAT2

# Integrative Genomics Viewer (IGV)

# BAM read counting

# Post-alignment QC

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