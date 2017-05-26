
# Running the pipeline

This page illustrates how to run the pipeline on a small sample data
file with default parameters.  For real runs, the data to be analysed
and the various parameters to be used are specified in the
_nextflow.config_ file.  The details will be explained in another
section.

The sample data to be used is in the _input_ directory (in PLINK format as _sample.bed_, _sample.bim_, _sample.fam_). The default _nextflow.config_ file uses this, and so you can run the workflow through with this example.


# Running on your local computer 

This requires that all software dependancies have been installed.

`nextflow run  plink-qc.nf`

The workflow runs and output goes to the _output_ directory. In the _sample.pdf_ file, a record of the analysis can be found.


# Running with Docker on your local computer

Execute 

`nextflow run  plink-qc.nf -profile docker`



