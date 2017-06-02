### Basic Usage

The Coverage_Mapping handler generates text-based histograms using [BEDTools](http://bedtools.readthedocs.org/en/latest/)' `coverage` tool. This script accepts a list of BAM files as its input and will generate a histogram for each BAM file specified. Summary statistics such as the average coverage, median coverage, and maximum coverage are also calculated. To run Coverage_Mapping, all common variables and handler-specific variables must be defined within the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/config). Once the variables have been defined, Coverage_Mapping can be submitted to a job scheduler with the following command (assuming that you are in the directory containing `sequence_handling`):

```shell
./sequence_handling Coverage_Mapping Config
```

Where Config is the full file path to the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/configuration).

### Handler-Specific Variables

The following are a list of variables that need to be defined within [`Config`](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). In addition to the handler-specific variables, all common variables must be defined.

| Variable | Function |
| -------- | -------- |
| `CM_QSUB` | QSub settings for batch submission. Recommended settings are `"mem=22gb,nodes=1:ppn=16,walltime=24:00:00"`. |
| `BAM_LIST` | A list of full file paths to the finished BAM files. This can be generated with [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh). |
| `REGIONS_FILE` | A list of regions over which coverage should be calculated, in BED format, specific to the reference genome that was used in [Read_Mapping](https://github.com/MorrellLAB/sequence_handling/wiki/Read_Mapping). This is primarily used for exome capture data. For whole-genome sequencing, leave this variable blank. |

### Output

Coverage_Mapping generates summary statistics for each BAM file specified. The statistics can be found at

```shell
${OUT_DIR}/Coverage_Mapping/${PROJECT}_coverage_by_window_summary_stats.txt
${OUT_DIR}/Coverage_Mapping/${PROJECT}_coverage_by_bp_summary_stats.txt
```

There are two different methods of calculating the statistics for exome capture data. Coverage by window statistics summarize the distributions of coverages in each exome capture region, without regard to how many base pairs are at that coverage. Coverage by bp (base pair) statistics summarize the distribution of coverage based on how many base pairs are at each coverage. **Coverage by base pair statistics are recommended as more accurate.**

The original BEDTools histograms can be found in the `Histograms` directory. Visual diagrams of these histograms are planned for a future version of Coverage_Mapping and will be found under `Plots`.

### Dependencies

Coverage_Mapping depends on [BEDTools 2.17.0](http://bedtools.readthedocs.org/en/latest/) and [R](https://cran.r-project.org/) for generating the coverage maps. Note that Coverage_Mapping is very sensitive to the version of BEDTools. In addition, [PBS](http://www.pbsworks.com/) and [GNU Parallel](http://www.gnu.org/software/parallel/) are required for basic operation.

#### Next: [Indel_Realignment](https://github.com/MorrellLAB/sequence_handling/wiki/Indel_Realignment)