
The main pipeline is the PLINK QC pipeline. It takes as input PLINK bed,bim,fam files and performs quality control on  the data according to the parameters specified in the config file.

The Nextflow script file is called *plink-qc.nf*. This could be called, for example, by running `nextflow run plink-qc.nf`. More details of running options can be found in [[Pipeline options]].

The output of the QC is a set of PLINK files that can be used for GWAS, as well as PDF report that describes the QC steps.

# Input 

There are two possible inputs to this pipeline: a set of PLINK files, or the calls in
Illumina TOP/BOTTOM format.


## PLINK format

We expect that most users will run the pipeline giving as input PLINK 1.9 bed, bim and fam filess. In this mode, the pipeline is capable of doing QC on any number of input file sets. The key Nextflow parameters to set are:

* `work_dir` : the directory in which you will run the workflow. This will typically be the _h3agwas_ directory which you cloned;
* input, output and script directories: the default is that these are subdirectories of the `work_dir` and there'll seldom be reason to change these;
* `input_pat` : this typically will be the base name of the PLINK files you want to process (i.e., do not include the file suffix). But you could be put any Unix-style glob here. The workflow will match files in the relevant `input_dir` directory;
* `high_ld_regions_fname`: this is optional -- it is a list of regions which are in very high LD -- and are exclude when checking for relationships ((https://www.cog-genomics.org/plink/1.9/filter#mrange_id))

## Illumina TOP/BOTTOM format

