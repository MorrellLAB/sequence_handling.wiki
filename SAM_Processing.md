### Basic Usage

The SAM_Processing handler sorts, de-duplicates, and adds read groups to the SAM files produced from [Read_Mapping](https://github.com/MorrellLAB/sequence_handling/wiki/read_mapping.sh) into finished BAM files. This script utilizes [Picard](http://broadinstitute.github.io/picard/) or [SAMTools](http://www.htslib.org/) (user choice) to carry out the processing of the SAM files. In addition, it creates before and after statistics using the `flagstat` function of [SAMTools](http://www.htslib.org/). To run SAM_Processing, all common variables and handler-specific variables must be defined within the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/config). Once the variables have been defined, SAM_Processing can be submitted to a job scheduler with the following command (assuming that you are in the directory containing `sequence_handling`):

```shell
./sequence_handling SAM_Processing Config
```
Where Config is the full file path to the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/configuration).

### Handler-Specific Variables

The following are a list of variables that need to be defined within [`Config`](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). In addition to the handler-specific variables, all common variables must be defined.

| Variable | Function | Method |
| -------- | -------- | ------ |
| `METHOD` | Which program should be used to process the SAM files. Choose from `'picard'` (recommended) or `'samtools'`. | Picard and SAMtools |
| `SP_QSUB` | QSub settings for batch submission. Recommended settings are `"mem=22gb,nodes=1:ppn=8,walltime=24:00:00"`. | Picard and SAMtools |
| `MAPPED_LIST` | A list of full file paths to the read-mapped samples. This is not created by Read_Mapping, but can be generated using [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh). | Picard and SAMtools |
| `INDEX_TYPE` | Choose between BAI and CSI indecies to be generated [details](https://github.com/MorrellLAB/sequence_handling/wiki/SAM_Processing#sam_processing-indecies)| Picard and SAMtools |
| `PICARD_JAR` | The full file path for the Picard jar file. | Picard |
| `MAX_MEM` | The most amount of memory that can be used, formatted like `22g`. Default is 22g. | Picard |
| `MAX_FILES` | The maximum number of file handles that can be used. For UNIX systems, the per-process maximum number of files that can be open may be found with `ulimit -n`. Set slightly under this value. Default is 1000. | Picard |
| `TMP` | An optional variable that tells Picard where to store temporary files. Only use if you've had issues running out of temp space. Otherwise, leave blank. | Picard |

Note: If using SAMtools to process the SAM files (`METHOD=samtools`), then the last four variables may be left blank since they are only used for processing with Picard.

### SAM_Processing Indecies

BAM files must be indexed for downstream analyses, There are two types of indecies: BAI and CSI. BAI indecies are recognized by every program, but have a limit of ~536 mbp per chromosome; CSI indecies do not have this limitation but are only recognized by some programs written in C or C++. This excludes the Genome Analysis Toolkit (GATK)

### Output

SAM_Processing creates sorted, deduplicated BAM files that have read groups marked. The finished .bam files and indexed .bai files will be generated at

```shell
${OUT_DIR}/SAM_Processing/${METHOD}/Finished/${SAMPLE}_finished.bam
```

where `${OUT_DIR}` and `${PROJECT}` are specified in the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration) and `${METHOD}` is either SAMtools or Picard. Metrics about the input SAM files, output BAM files, and deduplication step can be found under the SAM_Processing directory when using the Picard method. Note that a list of finished BAM files is **not** generated from SAM_Processing. However, [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh) can be used to make one.

For processing with SAMtools (not Picard), a reference genome is necessary. If your reference genome is not indexed, SAM_Processing generates an index file for the reference genome in the same directory as the reference genome. Please make sure you have write permissions for said directory. After indexing SAM_Processing will exit, so you will need to run SAM_Processing again to process SAM files.

After running SAM_Processing, there are three options for further processing.

1. [Quality_Assessment](https://github.com/MorrellLAB/sequence_handling/wiki/Quality_Assessment) can be used for more complete quality assurance.
2. [Coverage_Mapping](https://github.com/MorrellLab/sequence_handling/wiki/Coverage_Mapping) can be used to generate a coverage map for each BAM file.
3. [Indel_Realignment](https://github.com/MorrellLab/sequence_handling/wiki/Indel_Realignment) can be used to realign reads near insertions and deletions. This is useful if you intend to call SNPs later in your pipeline.

### Dependencies

SAM_Processing depends on [Picard](http://broadinstitute.github.io/picard/) (which depends on [Java](https://www.java.com/en/)) or [SAMTools](http://www.htslib.org/) for all processing needs. [SAMTools](http://www.htslib.org/) is used for generating the alignment statistics for both methods. In addition, [PBS](http://www.pbsworks.com/) and [GNU Parallel](http://www.gnu.org/software/parallel/) are required for basic operation.

#### Next: [Coverage_Mapping](https://github.com/MorrellLab/sequence_handling/wiki/Coverage_Mapping) or [Indel_Realignment](https://github.com/MorrellLab/sequence_handling/wiki/Indel_Realignment)