# `Assess_Quality.sh`

### Basic Usage

The `Assess_Quality.sh` script runs [_FastQC_](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) on a list of samples. To run `Assess_Quality.sh`, all variables must be defined within the file itself. This is accomplished by opening `Assess_Quality.sh` in your favorite text editor and following instructions in the usage information section. Once the variables have been defined, `Asses_Quality.sh` needs to be submitted to a job scheduler. The script is set up for [PBS](http://www.pbsworks.com/) and submitting `Assess_Quality.sh` is done with the following command:

```shell
qsub Assess_Quality.sh
```

After the job has run, a list of _FastQC_ Zip files will be generated for use with [`Read_Depths.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/Read_Depths.sh), please view the output file from the job submission to obtain the path to the list.

### Variables

The following are a list of variables that need to be defined within `Assess_Quality.sh`, read the output file generated from the job submission to get the path to the list.

| Variable | Line | Function |
| -------- | ---- | -------- |
| Email | 5 | Sets an email address for notifications of job status |
| SAMPLE_INFO | 42 | A list of samples to run _FastQC_ on |
| OUT | 46 | A directory to place the output files from _FastQC_ |

### Output

`Assess_Quality.sh` will output a series of HTML and Zip files from _FastQC_. To view the HTML files, open them using your favorite web browser. The Zip files are used for `Read_Depths.sh`; for [MSI](http://www.msi.umn.edu) users, using Fasterqc will combine all FastQC reports into a single image. To do this, change into the output directory and run the following commands while logged in to the Lab node:

```shell
module load riss_util
fasterqc.pl
```

### Dependencies

`Assess_Quality.sh` depends on [_FastQC_](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/), the [_Portable Batch System_](http://www.pbsworks.com/), and [_GNU Parallel_](http://www.gnu.org/software/parallel/) to run. All of these are available through MSI; for those not on MSI, please download and install these separately or modify the script to work with your tools.

#### Next: [`Read_Depths.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/Read_Depths.sh)
