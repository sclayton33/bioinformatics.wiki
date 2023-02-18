# Overall Flow of the Pipeline

1. Ensure that all necessary software is installed and working, described below.
2. Obtain the necessary reference genome (.fa) and corresponding annotations (.gtf) file, described above.
3. 

# Reference Genome and Annotations

You will need a reference genome (.fa) for your species of interest and the corresponding annotations file (.gtf). These **MUST** be from the **same source** and correspond with the **same version** of reference genome in order to work properly. I.e., GRCm38.102 reference genome must also have an annotation file built for GRCm38.102, and these should be obtained from the same source.

- Probably the two most common sources are [Ensembl](https://useast.ensembl.org/index.html) and [UCSC](https://hgdownload.soe.ucsc.edu/downloads.html). Others include [1000 Genomes](https://www.internationalgenome.org/) and [NCBI Reference](https://www.ncbi.nlm.nih.gov/data-hub/genome/). NCBI is rarely used directly.

You will need an index for the reference genome as well. HISAT2 provides pre-built indexes for some species and reference versions. HISAT2 can also generate an index, but this typically requires at least 160 GB of RAM.

# List of Programs

This is meant to be a mostly exhaustive list of the software used in this pipeline, in no specific order. You can refer to [here](https://rnabio.org/module-00-setup/0000/10/01/Installation/) for some additional info. Some of these programs can be installed through your pacakge manager, depending on what distro you're using. Others you will either need to download a pre-compiled binary and execute yourself or build from source.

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

### Sleuth (R lib from source)

[Source](https://pachterlab.github.io/sleuth/download). Install with
```
devtools::install_github("pachterlab/sleuth")
```