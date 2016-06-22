### Basic Usage

Indel_Realignment uses [GATK](https://www.broadinstitute.org/gatk/) to realign reads near regions of insertions or deletions (indels). To run Indel_Realignment, all common and wrapper-specific variables must be defined within the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). Once the variables have been defined, Indel_Realignment can be submitted to a job scheduler with the following command:


```shell
./sequence_handling Indel_Realignment Config
```

Where `Config` is the full file path to the configuration file.

### Handler-Specific Variables

The following are a list of variables that need to be defined within [`Config`](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). In addition to the handler-specific variables, all common variables must be defined.

| Variable | Function |
| -------- | -------- |
| `IR_QSUB` | QSub settings for batch submission. Recommended settings are `"mem=22gb,nodes=1:ppn=4,walltime=48:00:00"`. |
| `BAM_LIST_NAME` | The list of processed BAM files. You can use [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh) to make one. |
| `GATK_JAR` | The full file path to the GATK jar file. |
| `MAX_MEMORY` | The most amount of memory that GATK can use. 22g is the maximum allowed. |
| `MODEL` | The model to be used for indel realignment. Choose from `'KNOWNS_ONLY'`, `'USE_READS'`, or `'USE_SW'`. |
| `LOG_ODDS` | The log odds score that should be used. Default is 0.4. |
| `KNOWN_INDELS` | The full file path to the VCF file describing known indels. |
| `TARGET_INTERVALS` | The target intervals to be used. If you don't already have this file, Indel_Realignment can generate one for you. You may need to increase the walltime in `IR_QSUB`. |

### Output

Indel_realignment generates an intervals file if you don't already have one. It will be located, along with aligned BAM files and indexed .bai files, under

```shell
${OUT_DIR}/Indel_Realignment/${SAMPLE}.realigned.bam
```
where `${OUT_DIR}` is specified in the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). 

### Dependencies

Indel_Realignment depends on [GATK](https://www.broadinstitute.org/gatk/) (which depends on [Java](https://www.java.com/en/)) and the [Portable Batch System](http://www.pbsworks.com/) to run. If you want to use a different job scheduler, you will need to modify this script extensively.
