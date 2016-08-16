### Basic Usage

Indel_Realignment uses [GATK](https://www.broadinstitute.org/gatk/) to realign reads near regions of insertions or deletions (indels). This step is necessary for some SNP callers, but may not be useful depending on your analysis pipeline. To run Indel_Realignment, all common and wrapper-specific variables must be defined within the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). Once the variables have been defined, Indel_Realignment can be submitted to a job scheduler with the following command (assuming that you are in the directory containing `sequence_handling`):


```shell
./sequence_handling Indel_Realignment Config
```

Where `Config` is the full file path to the configuration file.

### Handler-Specific Variables

The following are a list of variables that need to be defined within [`Config`](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). In addition to the handler-specific variables, all common variables must be defined.

| Variable | Function |
| -------- | -------- |
| `IR_QSUB` | QSub settings for batch submission. Recommended settings are `"mem=22gb,nodes=1:ppn=4,walltime=48:00:00"`. |
| `BAM_LIST_NAME` | The list of full file paths to the finished BAM files. You can use [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh) to make one. |
| `GATK_JAR` | The full file path to the GATK jar file. |
| `MAX_MEMORY` | The most amount of memory that GATK can use. 22g is the maximum allowed. |
| `MODEL` | The model to be used. Choose from `'KNOWNS_ONLY'`, `'USE_READS'`, or `'USE_SW'`. |
| `LOG_ODDS` | The log odds score that should be used. Default is 0.4. |
| `KNOWN_INDELS` | The full file path to the VCF file describing known indels. |
| `TARGET_INTERVALS` | The target intervals to be used. If you don't already have this file, Indel_Realignment can generate one for you. |

### Output

Indel_realignment generates an intervals file if you don't already have one. It will be located, along with the aligned BAM files and indexed .bai files, under

```shell
${OUT_DIR}/Indel_Realignment
```
where `${OUT_DIR}` is specified in the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). 

### Dependencies

Indel_Realignment depends on [GATK](https://www.broadinstitute.org/gatk/) (which depends on [Java](https://www.java.com/en/)) and the [Portable Batch System](http://www.pbsworks.com/) to run. If you want to use a different job scheduler, you will need to modify this script extensively.

#### Next: Your own downstream pipeline for SNP calling and/or genomic analysis. [ANGSD-wrapper](https://github.com/mojaveazure/angsd-wrapper) can be used to calculate summary statistics from next generation sequencing data and was designed with `sequence_handling` output in mind.