### Basic Usage

The Variant_Recalibrator handler uses the [Genome Analysis Toolkit (GATK)](https://software.broadinstitute.org/gatk/) and user-provided prior sets of "truth" variants to create a model that attempts to separate true variants from false positives. A VCF file is output with the FILTER field annotated with either "PASS" or a label that denotes a false positive. Because Variant_Recalibrator requires a large training set, it will not function properly on datasets with less than 30 samples.

To run Variant_Recalibrator, all common variables and handler-specific variables must be defined within the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/config). Once the variables have been defined, Variant_Recalibrator can be submitted to a job scheduler with the following command (assuming that you are in the directory containing `sequence_handling`):

```shell
./sequence_handling Variant_Recalibrator Config
```

Where Config is the full file path to the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/configuration).

### Handler-Specific Variables

The following are a list of variables that need to be defined within [`Config`](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). In addition to the handler-specific variables, all common variables must be defined.

| Variable | Function |
| -------- | -------- |
| `VR_QSUB` | QSub settings for batch submission. Recommended settings are `"mem=250gb,nodes=1:ppn=16,walltime=24:00:00"`. |
| `GVCF_LIST` | A list of full file paths to the GVCF files. This can be generated with [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh). |
| `THETA` | Genotype_GVCFs uses the `THETA` parameter under Haplotype_Caller. The nucleotide diversity per base pair (Watterson's theta). This varies per species. For barley: 0.008 For soybean: 0.001 |
| `REF_DICT` | The reference dictionary, which should end in `.dict`. |
| `NUM_CHR` | The number of chromosomes or chromosome parts the reference has. It is an integer value which varies per species. For barley: 15 (7*2 chromosome parts + chrUn) For soybean: 20 (this excludes scaffolds) |
| `PLOIDY` | The sample ploidy. Highly inbred samples (most barleys) will have a ploidy of 1. |

### Output

Variant_Recalibrator generates a recalibrated VCF file. The VCF file can be found at

```shell
${OUT_DIR}/Variant_Recalibrator
```

### Dependencies

Variant_Recalibrator depends on [GATK](https://software.broadinstitute.org/gatk/) for recalibrating the VCF and [VCFtools](https://vcftools.github.io/man_latest.html) for combining the chromosomal VCF parts. [Python3](https://www.python.org/), [PBS](http://www.pbsworks.com/), and [GNU Parallel](http://www.gnu.org/software/parallel/) are also required for operation. Please check the [dependencies page](https://github.com/MorrellLab/sequence_handling/wiki/Dependencies) to ensure that you are using the required version of each dependency.

#### Next: [Variant_Filtering](https://github.com/MorrellLAB/sequence_handling/wiki/Variant_Filtering)