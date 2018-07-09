### Basic Usage

The Haplotype_Caller handler uses the [Genome Analysis Toolkit (GATK)](https://software.broadinstitute.org/gatk/) to create a genomic variant call format (GVCF) file for each sample. This script requires a list of BAM files and the nucleotide diversity per base pair (Watterson's theta) as input. Due to the large amount of memory required, 
it is recommended to submit the task array to the "ram256g" queue on [MSI](https://www.msi.umn.edu/).

To run Haplotype_Caller, all common variables and handler-specific variables must be defined within the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/config). Once the variables have been defined, Haplotype_Caller can be submitted to a job scheduler with the following command (assuming that you are in the directory containing `sequence_handling`):

```shell
./sequence_handling Haplotype_Caller Config
```

Where Config is the full file path to the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/configuration).

### Handler-Specific Variables

The following are a list of variables that need to be defined within [`Config`](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). In addition to the handler-specific variables, all common variables must be defined.

| Variable | Function |
| -------- | -------- |
| `HC_QSUB` | QSub settings for batch submission. Recommended settings are `"mem=250gb,nodes=1:ppn=24,walltime=24:00:00"`. |
| `HC_QUEUE` | The specific queue where the job will be submitted. Attempting to run sequence_handling while on a different server than the one specified will create an error message. Choose from: `"lab"`, `"mesabi"`, `"ram256g"`, or other queues shown [here](https://www.msi.umn.edu/queues). Recommended queue is `"ram256g"`. |
| `FINISHED_BAM_LIST` | A list of full file paths to the finished BAM files. This can be generated with [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh). |
| `THETA` | The nucleotide diversity per base pair (Watterson's theta). This varies per species. For barley: 0.008 For soybean: 0.001 |
| `DO_NOT_TRIM_ACTIVE_REGIONS` | If true, GATK will not trim down the active region from the full region (active + extension) to just the active interval for genotyping. Helps prevent false negative calls at the cost of more runtime and memory. |
| `FORCE_ACTIVE` | If true, all bases will be considered active regions. Helps prevent false negative calls at the cost of more runtime and memory. |

### Output

Haplotype_Caller generates a GVCF file for each BAM file specified. The GVCF files can be found at

```shell
${OUT_DIR}/Haplotype_Caller
```

A list of files is **not** generated from Haplotype_Caller. However, you can generate one using [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh).

### Dependencies

Haplotype_Caller depends on [GATK](https://software.broadinstitute.org/gatk/) for generating the GVCFs. If the reference dictionary needs to be generated, Haplotype_Caller also depends on [Picard](http://broadinstitute.github.io/picard/). In addition, [PBS](http://www.pbsworks.com/) is required for basic operation. Please check the [dependencies page](https://github.com/MorrellLab/sequence_handling/wiki/Dependencies) to ensure that you are using the required version of each dependency.

#### Next: [Genotype_GVCFs](https://github.com/MorrellLAB/sequence_handling/wiki/Genotype_GVCFs)