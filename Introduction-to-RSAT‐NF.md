Welcome to the rsat-nf wiki!

RSAT-NF is a nextflow pipeline to implementation of the workflow by Ksouri et al: https://academic.oup.com/plphys/article/185/3/1242/6094791

The pipeline uses available docker/singularity containers to allow for reproducible execution

# Use example

1.- Download the example input data from this repository, or use your own generated data.

2.- Generate a samplesheet to select the input data

3.- Generate a config file to configurate nextflow run. RSAT has some specific requirements when using singularity, which is already prepared in the the example config file. Use it as template to customize it to your needs

4.- Run!

## 1.- Downloading the data

This repository holds some data generated to be used as an example:

- Pregenerated modules
- Default values for analysis in config file

Beyond that, some data must be downloaded and provided by the user:  The reference sequence of the interested organisms must be downloaded, and there are two ways to to that:

- By turning to "true" the download_genome variable in config. This also requires to the "server" and "organism" variable, to indicate which one to download and from where to download. This is the recommended way to download genoms, as RSAT handles the file location. Any RSAT server can be used to download sequences, and previously downloaded organisms are compatible with the nf-pipeline, as download only need to be executed once.

- By using external files predownloaded. For example, by downloading the relevant files from ensemble (DNA sequence, GTF, etc). Once downloaded, sequence and gtf files must both be set in the config. This is only stated to be used with organism not supported by any RSAT server. For any organisms already available.


In config, results variable indicates where the folder to save the generated data.

## 2.- Generate a module samplesheet

When providing pregenerated modules, a samplesheet for them must be generated: an example is privided in the example folder:

Modules contains a list of genes for each sample for the analysis, at one gene per line:

```
PRUPE_8G002900
PRUPE_8G005100
PRUPE_8G024000
PRUPE_8G024500
PRUPE_8G031200
PRUPE_8G038700
PRUPE_8G053300
PRUPE_8G065400
PRUPE_8G067800
```

Each sample should have its own module list indicated in the samplesheet.csv file, with headers "id" and "module".

```
id,module
M11,examples/modules/M11.txt
M12,examples/modules/M12.txt
M13,examples/modules/M13.txt
M14,examples/modules/M14.txt
```
Then, variable "modules" in nextflow.config should point to this samplesheet.csv file.

## 3.- Generating or updating the config file

Parameters that must be set to run the pipeline are:

* results: the folder to save results
* modules: the samplesheet to use as input (samplename, path)

Rest of parameters are set to an example default. They must be adapted to an adequate value, but most of defaults should be good for many situations. This includes:

- Filenames of outputs
- Resources available for each process
- The organism and reference genomes
- pvalue and other statistical values (10⁻⁴)
- Fragment length and standard deviation for random generation of modules (200, 50)
- Number of clusters and genes to generate modules (50, 10)
- Position of the upstream region that will be analyzed (background_sheet)
- List of Gene names
...

## 4.- Run

Run the pipeline with

```
nextflow run main.nf -c nextflow.config -profile <docker/singularity>

```

To run the pipeline with the selected containerization method. 

## HPC compatibility

The default config comes with slurm profile, aiming to add compatibility with HPC clusters. By default, uses -qos=short to use the short queue of your HPC, which may or may not exist as a your option. Check and update the queue before running the pipeline