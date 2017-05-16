
This section describes the various ways in which the pipeline can be run in different computational environment

# Standard Nextflow options

The following Nextflow options may be very useful.

## Specifying options

When you run the the scripts there are a number of different options that you might want to use. These options are specified by using  the `-flag` or `--flag` notation. The flags with a single hyphen (e.g. `-resume`) are standard Nextflow options applicable to all Nextflow scripts. The flags with a double hyphen (e.g., `--pi_hat`) are options that are specific to _our_ scripts.  *Take care not to mix this up as it's an easy error to make, and may cause silent errors to occur.*


## Partial execution and resuming execution

Often a workflow may fail in the middle of execution because there's a problem with data (perhaps a typo in the name of a file), or you may want to run the workflow with slightly different parameters. Nextflow is very good in detecting what parts of the workflow need to re-executed -- use the `-resume` option. 

## Cleaning up 

If you want to clean up your work directory, say `nextflow clean`.

## Workflow overview, and timing

Nextflow provides [several options](https://www.nextflow.io/docs/latest/tracing.html) for visualising and tracing workflow. See the Nextflow documentation for details. Two of the options are:

* A nice graphic of a run of your workflow

    `nextflow run plink-qcnf -with-dag quality-d.pdf`

* A timeline of your workflow and individual processes (produced as an html file).

    `nextflow run <pipeline name> -with-timeline time.html`

    This is useful for seeing how long different parts of your process took. Also useful is peak virtual memory used, which you may need to know if running on very large data to ensure you have a big enough machine and specify the right parmeters.


# Running the workflow in different environment

In the  quick start we gave an overview of running our workflows in different environment. Here we go through all the options, in a little more detail

## Running natively on a machine


## Running  on a local machine with Docker


## Running on a cluster 


## Running on a cluster with Docker




## Running on Amazon EC2

Of course, you can do your own custom set up. But we provide an Amazon AMI that allows you to use Amazon very easilyl.


1. We assume you have an Amazon AWS account and have some familiariy with EC2. The easiest way to run is by building am Amazon Elastic File System (EFS) which persists between runs. Each time you run,  you attach the EFS to the cluster you use. We assume you have
* Your Amazon accessKey and secretKey
* you have the ID of your EFS
* you have the ID of the subnet you will use for your Amazon EC2.

Something like this should be put in the nextflow config file

```
    aws {
     accessKey ='AAAAAAAAAAAAAAAAA'
     secretKey = 'raghdkGAHHGH13hg3hGAH18382GAJHAJHG11'
     region    ='eu-west-1'
    }

    cloud {
             ...
             ...
             ... other options
             imageId = "ami-94c9ebe7"      // AMI which has cloud-init installed
             sharedStorageId   = "fs-XXXXXXXXX"   // Set a common mount point for images
             sharedStorageMount = "/mnt/shared 
   	     subnetId = "subnet-XXXXXXX" 
    }
```

2. Create the cloud. For the simple example, you only need to have one machine. If you have many, big files adjust accordingly.

    `nextflow cloud create h3agwascloud -c 1`
 
    The name of the cluster is your choice.
    

3.  If successful, you will be given the ID of the headnode of the cluster to log in. You should see a message like

4. ssh into the head node of your Amazon cluster. The EFS is mounted onto `/mnt/shared`. In our example, we will analyse the files sampleA.{bed,bim,fam} in the /mnt/shared/input directory

5. Run the workflow -- you can run directly from github. The AMI doesn't have any of the bioinformatics software installed.  Specify the docker profile and nextflow will run using Docker, fetching any necessary images.

    `nextflow run h3abionet/h3agwas --work_dir /mnt/share --input_pat sampleA --max_plink_cores 2 -profile docker`

6. The output can be found in /mnt/shared/output. The file sampleA.pdf is a report of the analysis that was done.

7. Remember to shutdown the Amazon cluster to avoid unduly boosting Amazon's share price.

    `nextflow cloud shutdown h3agwascloud`

## Running on DockerSwarm

We have successfully tested the workflow on two different Docker Swarm environements. Use the _dockerSwarm_ profile.

We assume all the data is visible to all nodes in the swarm. Log into the head node of the Swarm and run your chosed workflow -- for example

`nextflow run plink-qc.nf -profile dockerSwarm`


