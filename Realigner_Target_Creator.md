### Basic Usage

The Realigner_Target_Creator handler uses the [Genome Analysis Toolkit (GATK)](https://software.broadinstitute.org/gatk/) v3.8 or earlier to create .intervals files to be used with [Indel_Realigner](https://github.com/MorrellLAB/sequence_handling/wiki/Indel_Realigner). **Important note:** GATK 4 no longer has indel realignment functionality, please use GATK v3.8 or earlier for this step. 

To run Realigner_Target_Creator, all common variables and handler-specific variables must be defined within the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/config). Once the variables have been defined, Realigner_Target_Creator can be submitted to a job scheduler with the following command (assuming that you are in the directory containing `sequence_handling`):

```shell
./sequence_handling Realigner_Target_Creator Config_Indel_Realign
```

Where Config is the full file path to the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/configuration).

### Handler-Specific Variables

The following are a list of variables that need to be defined within [`Config_Indel_Realign`](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). In addition to the handler-specific variables, all common variables must be defined.

| Variable | Function |
| -------- | -------- |
| `RTC_QSUB` | QSub settings for batch submission. Recommended settings are `"mem=22gb,nodes=1:ppn=16,walltime=24:00:00"`. |
| `RTC_BAM_LIST` | A list of full file paths to the processed BAM files. This can be generated with [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh). |

### Output

Realigner_Target_Creator generates a single .intervals file for each sample. The .intervals files can be found at

```shell
${OUT_DIR}/Realigner_Target_Creator
```

No changes are made to the input BAM files for this handler.

### Dependencies

Realigner_Targets_Creator depends on the [GATK](https://software.broadinstitute.org/gatk/) v3.8 or earlier and [Java](https://www.java.com/en/). In addition, [PBS](http://www.pbsworks.com/) is required for basic operation. Please check the [dependencies page](https://github.com/MorrellLab/sequence_handling/wiki/Dependencies) to ensure that you are using the required version of each dependency.

#### Next: [Indel_Realigner](https://github.com/MorrellLAB/sequence_handling/wiki/Indel_Realigner)