# `Quality_Trimming.sh`

### Basic Usage

The `Quality_Trimming.sh` script trims samples based on quality to remove low-quality regions. This script utilizes [_Sickle_](https://github.com/vsbuffalo/sickle), [_Scythe_](https://github.com/vsbuffalo/scythe), and [_Seqqs_](https://github.com/morrelllab.seqqs) to perform the trimming. Currently, it only works on paired-end data. To run `Quality_Trimming.sh`, all variables must be defined within the file itself. This is accomplished by opening `Quality_Trimming.sh` in your favorite text editor and following instructions in the usage information section. Once the variables have been defined, `Quality_Trimming.sh` needs to be submitted to a job scheduler. The script is set up for [PBS](http://www.pbsworks.com/) and submitting `Quality_Trimming.sh` is done with the following command:

```shell
qsub Quality_Trimming.sh
```

After the job has run, a list of trimmed FastQ files will be generated for use with [`read_mapping_start.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/read_mapping_start.sh), please view the output file from the job submission to obtain the path to the list.

### Variables

The following are a list of variables that need to be defined within `Quality_Trimming.sh`, read the output file generated from the job submission to get the path to the list.

| Variable | Line | Function |
| -------- | ---- | -------- |
| Email | 5 | Sets an email address for notifications of job status |
| SEQQS_DIR | 51 | The full path to the directory in which _Seqqs_ is stored |
| SAMPLE_INFO | 56 | A list of samples to trim |
| FORWARD_NAMING | 62 | Extension for forward files |
| REVERSE_NAMING | 63 | Extension for reverse files |
| PROJECT | 66 | A name that describes the project you are working on |
| SCRATCH | 69 | A directory that will hold results |

### Output

`Quality_Trimming.sh` creates trimmed FastQ files for each sample. It also generates trimming statistics to help assess quality both before and after trimming. It is still recommended that [`Assess_Quality.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/Assess_Quality.sh) be used for more complete quality assurance. In addition, a list of all trimmed files will be output for use with other scripts.

### Dependencies

`Quality_Trimming.sh` depends on [_Sickle_](https://github.com/vsbuffalo/sickle), [_Scythe_](https://github.com/vsbuffalo/scythe), and [_Seqqs_](https://github.com/morrelllab.seqqs) to perform the trimming. These are not installed on MSI and must be installed separately. The [`installer.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/installer.sh) script has the ability to download and install these three programs from GitHub by passing the `install` argument. Furthermore, [PBS](http://www.pbsworks.com/) and [_GNU Parallel_](http://www.gnu.org/software/parallel/) are required for basic running. Finally, [R](http://cran.r-project.org/) is required for plotting trimming statistcs.

#### Next: [`read_mapping_start.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/read_mapping_start.sh)
