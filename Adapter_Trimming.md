### Basic Usage

The Adapter_Trimming handler trims junk adapter sequences off of sample reads. This script utilizes [Scythe](https://github.com/vsbuffalo/scythe), which can be run on paired-end or single-end data. Adapter_Trimming takes FastQ, FastA, or gzipped FastQ/FastA files as input and returns gzipped FastQ or FastA files. [Scythe](https://github.com/vsbuffalo/scythe) uses a Bayesian model with a prior contaminant estimate instead of a fixed number of mismatches. For more information, please read the [Scythe documentation](https://github.com/vsbuffalo/scythe). 

To run Adapter_Trimming, all common and handler-specific variables must be defined within the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). Once the variables have been defined, Adapter_Trimming can be submitted to a job scheduler with the following command (assuming that you are in the directory containing `sequence_handling`):

```shell
./sequence_handling Adapter_Trimming Config
```

Where `Config` is the full file path to the configuration file.

### Handler-Specific Variables

The following are a list of variables that need to be defined within [`Config`](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). In addition to the handler-specific variables, all common variables must be defined.

| Variable | Function |
| -------- | -------- |
| `AT_QSUB` | QSub settings for batch submission. Recommended settings are `"mem=1gb,nodes=1:ppn=4,walltime=10:00:00"`. |
| `RAW_SAMPLES` | The list of raw samples to be processed, which can be generated using [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh). This should be a plain text file with one file path per line. |
| `FORWARD_NAMING` | Shared suffix for forward reads. Example: If your files are named `sample1_R1.fastq` and `sample2_R1.fastq`, then `FORWARD_NAMING=_R1.fastq` |
| `REVERSE_NAMING` | Shared suffix for reverse reads. Example: If your files are named `sample1_R2.fastq` and `sample2_R2.fastq`, then `REVERSE_NAMING=_R2.fastq` |
| `ADAPTERS` | A plain text or FastA file with the adapter sequences. These sequences will depend on the technology and platform used for sequencing, but most common adapters for various platforms can be found online. |
| `PRIOR` | A prior contaminate estimate for [Scythe](https://github.com/vsbuffalo/scythe). Scythe's documentation suggests starting at 0.05 and then experimenting as needed. |

Note: If you have single-end samples, leave `FORWARD_NAMING` and `REVERSE_NAMING` filled with values that do**not** match your samples. If none of your samples match the forward or reverse naming suffixes, Adapter_Trimming will automatically assume that the samples are single-end.

### Output

Adapter_Trimming creates a trimmed, gzipped FastQ file for each sample. If you have paired end data, then each sample should have a `samplename_Forward_ScytheTrimmed.fastq.gz` and a `samplename_Reverse_ScytheTrimmed.fastq.gz`. If you're only getting `samplename_Single_ScytheTrimmed.fastq.gz`, then you have likely entered `FORWARD_NAMING` and/or `REVERSE_NAMING` incorrectly.

In addition, a list of all trimmed files will be output for use with other handlers. The full file path to this list will be

```shell
${OUT_DIR}/Adapter_Trimming/${PROJECT}_trimmed_adapters.txt
```

where `${OUT_DIR}` and `${PROJECT}` are specified in the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration).

After running Adapter_Trimming, there are three options for further processing.

1. [Quality_Assessment](https://github.com/MorrellLAB/sequence_handling/wiki/Quality_Assessment) can be used to re-check adapter contamination for each sample to ensure quality. This is the recommended workflow.
2. [Quality_Trimming](https://github.com/MorrellLAB/sequence_handling/wiki/Quality_Trimming) can be used to trim low quality bases. This is not necessary when Read_Mapping with [BWA-MEM](http://bio-bwa.sourceforge.net/) and so it is recommended that you skip this step and go to Read_Mapping.
3. [Read_Mapping](https://github.com/MorrellLAB/sequence_handling/wiki/Read_Mapping) can be used to map paired-end or GBS reads to a reference genome with [BWA-MEM](http://bio-bwa.sourceforge.net/).

### Dependencies

Adapter_Trimming depends on [Scythe](https://github.com/vsbuffalo/scythe) to perform the trimming. Furthermore, [PBS](http://www.pbsworks.com/) and [GNU Parallel](http://www.gnu.org/software/parallel/) are required for operation. Please check the [dependencies page](https://github.com/MorrellLab/sequence_handling/wiki/Dependencies) to ensure that you are using the required version of each dependency.

#### Next: [Quality_Assessment](https://github.com/MorrellLAB/sequence_handling/wiki/Quality_Assessment) or [Read_Mapping](https://github.com/MorrellLAB/sequence_handling/wiki/read_mapping)