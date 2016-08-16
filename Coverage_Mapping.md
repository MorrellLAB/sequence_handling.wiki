### Basic Usage

The Coverage_Mapping handler generates text-based histograms, or maps, from [BEDTools](http://bedtools.readthedocs.org/en/latest/)' `coverage` tool. This script accepts a list of BAM files as its input and will generate a coverage map for each BAM file specified. To run Coverage_Mapping, all common variables and handler-specific variables must be defined within the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/config). Once the variables have been defined, Coverage_Mapping can be submitted to a job scheduler with the following command (assuming that you are in the directory containing `sequence_handling`):

```shell
./sequence_handling Coverage_Mapping Config
```

Where Config is the full file path to the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/configuration).

### Handler-Specific Variables

The following are a list of variables that need to be defined within [`Config`](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). In addition to the handler-specific variables, all common variables must be defined.

| Variable | Function |
| -------- | -------- |
| `CM_QSUB` | QSub settings for batch submission. Recommended settings are `"mem=12gb,nodes=1:ppn=8,walltime=24:00:00"`. |
| `BAM_LIST` | A list of full file paths to the finished BAM files. This can be generated with [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh). |
| `REF_ANN` | A reference annotation, in either BED or GFF format, specific to the reference genome that was used in [Read_Mapping](https://github.com/MorrellLAB/sequence_handling/wiki/Read_Mapping). |

### Output

Coverage_Mapping generates coverage maps for each BAM file specified. The plots will be generated in pdf format and located at

```shell
${OUT_DIR}/Coverage_Mapping/CoveragePlots/${SAMPLE}_plot.pdf
```

### Dependencies

Coverage_Mapping depends on [BEDTools](http://bedtools.readthedocs.org/en/latest/) and [R](https://cran.r-project.org/) for generating the coverage maps. In addition, [PBS](http://www.pbsworks.com/) and [GNU Parallel](http://www.gnu.org/software/parallel/) are required for basic operation.

#### Next: [Indel_Realignment](https://github.com/MorrellLAB/sequence_handling/wiki/Indel_Realignment)