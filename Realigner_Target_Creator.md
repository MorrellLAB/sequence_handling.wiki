### Basic Usage

The Realigner_Target_Creator handler uses the [Genome Analysis Toolkit (GATK)](https://software.broadinstitute.org/gatk/) to create an intervals file to be used with [Indel_Realigner](https://github.com/MorrellLAB/sequence_handling/wiki/Indel_Realigner).  

To run Realigner_Target_Creator, all common variables and handler-specific variables must be defined within the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/config). Once the variables have been defined, Realigner_Target_Creator can be submitted to a job scheduler with the following command (assuming that you are in the directory containing `sequence_handling`):

```shell
./sequence_handling Realigner_Target_Creator Config
```

Where Config is the full file path to the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/configuration).

### Handler-Specific Variables

The following are a list of variables that need to be defined within [`Config`](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). In addition to the handler-specific variables, all common variables must be defined.

| Variable | Function |
| -------- | -------- |
| `RTC_QSUB` | QSub settings for batch submission. Recommended settings are `"mem=62gb,nodes=1:ppn=24,walltime=48:00:00"`. |
| `RTC_BAM_LIST` | A list of full file paths to the processed BAM files. This can be generated with [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh). |

### Output

Realigner_Target_Creator generates a single .intervals file for the project. The interval file can be found at

```shell
${OUT_DIR}/Realigner_Target_Creator/${PROJECT}.intervals
```

No changes are made to the input BAM files for this handler.

### Dependencies

Realigner_Targets_Creator depends on the [GATK](https://software.broadinstitute.org/gatk/) and [Java](https://www.java.com/en/). In addition, [PBS](http://www.pbsworks.com/) is required for basic operation. Please check the [dependencies page](https://github.com/MorrellLab/sequence_handling/wiki/Dependencies) to ensure that you are using the required version of each dependency.

#### Next: [Indel_Realigner](https://github.com/MorrellLAB/sequence_handling/wiki/Indel_Realigner)