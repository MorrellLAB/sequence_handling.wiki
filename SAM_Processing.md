### Basic Usage

The SAM_Processing handler sorts, de-duplicates, adds read groups to, and merges the SAM files produced from [Read_Mapping](https://github.com/MorrellLAB/sequence_handling/wiki/read_mapping.sh) into one finished BAM file. This script utilizes [Picard](http://broadinstitute.github.io/picard/) to carry out all processing of the SAM files. In addition, it creates before and after statistics using the `flagstat` function of [SAMTools](http://www.htslib.org/). To run SAM_Processing, all common variables and handler-specific variables must be defined within the [config](https://github.com/MorrellLAB/sequence_handling/wiki/config) file. Once the variables have been defined, SAM_Processing can be run with the following command:

```shell
sequence_handling SAM_Processing Config
```
Where Config is the full file path to the [config](https://github.com/MorrellLAB/sequence_handling/wiki/config) file.

Future features:
After the job has run, a list of sorted, deduplicated, and read grouped BAM files will be generated in addition to the merged BAM file.

### Handler-Specific Variables

The following are a list of variables that need to be defined within [`Config`](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). In addition to the handler-specific variables, all common variables must be defined.

| Variable | Line | Function |
| -------- | ---- | -------- |
| Email | 5 | Sets an email address for notifications of job status |
| SAMTools Definition | 43-45 | Define the path to the SAMTools installation or load it from a cluster |
| SAMPLE_INFO | 48 | A list of SAM files to process |
| REF_GEN | 51 | A reference sequence used in the sorting process |
| SCRATCH | 54 | A directory that will hold results |
| PROJECT | 57 | A name that describes the project you are working on |

### Output

SAM_Processing creates sorted, deduplicated BAM files that have read groups marked. In addition, it also generates a merged BAM file for other tasks such as variant calling, alignment statistics for all input SAM files, and the finished  unmerged BAM files. Finally, a list of all finished unmerged BAM files is generated.

### Dependencies

SAM_Processing depends on [Picard](http://broadinstitute.github.io/picard/) and [Java 1.8](https://www.java.com/en/) for all processing needs as well as [SAMTools 1.3.1](http://www.htslib.org/) for generating the alignment statistics. In addition, [PBS](http://www.pbsworks.com/) and [GNU Parallel](http://www.gnu.org/software/parallel/) are required for basic running.

#### Next: [Coverage_Mapping](https://github.com/MorrellLab/sequence_handling/wiki/Coverage_Mapping)