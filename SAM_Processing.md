### Basic Usage

The SAM_Processing handler sorts, de-duplicates, and adds read groups to the SAM files produced from [Read_Mapping](https://github.com/MorrellLAB/sequence_handling/wiki/read_mapping.sh) into finished BAM files. This script utilizes [Picard](http://broadinstitute.github.io/picard/) or [SAMTools](http://www.htslib.org/) (user choice) to carry out the processing of the SAM files. In addition, it creates before and after statistics using the `flagstat` function of [SAMTools](http://www.htslib.org/). To run SAM_Processing, all common variables and handler-specific variables must be defined within the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/config). Once the variables have been defined, SAM_Processing can be submitted to a job scheduler with the following command:

```shell
./sequence_handling SAM_Processing Config
```
Where Config is the full file path to the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/configuration).

### Handler-Specific Variables

The following are a list of variables that need to be defined within [`Config`](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). In addition to the handler-specific variables, all common variables must be defined.

| Variable | Function | Method |
| -------- | -------- | ------ |
| `METHOD` | Which program should be used to process the SAM files. Choose from `'picard'` (recommended, but longer) or `'samtools'` (quicker). | Picard and SAMtools |
| `SP_QSUB` | QSub settings for batch submission. Recommended settings are `"mem=12gb,nodes=1:ppn=8,walltime=24:00:00"`. | Picard and SAMtools |
| `MAPPED_DIRECTORY` | The full file path to the directory containing the read-mapped samples. If using [Read_Mapping](https://github.com/MorrellLAB/sequence_handling/wiki/Read_Mapping) then leave as `"${OUT_DIR}/Read_Mapping"`. | Picard and SAMtools |
| `PICARD_JAR` | The full file path for the Picard jar file. | Picard |
| `MAX_MEM` | The most amount of memory that can be used, formatted like `15g`. | Picard |
| `MAX_FILES` | The maximum number of file handles that can be used. For UNIX systems, the per-process maximum number of files that can be open may be found with `ulimit -n`. Set slightly under this value. | Picard |
| `TMP` | An optional variable that tells Picard where to store temporary files. Only use if you've had issues running out of temp space. Otherwise, leave blank. | Picard |

Note: if you're using SAMtools to process the SAM files (`METHOD=samtools`), then the last four variables may be left blank since they are only used for processing with Picard.

### Output

SAM_Processing creates sorted, deduplicated BAM files that have read groups marked. The finished .bam files and indexed .bai files will be generated at

```shell
${OUT_DIR}/SAM_Processing/finished_BAM/${SAMPLE}_finished.bam
```

where `${OUT_DIR}` and `${PROJECT}` are specified in the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). Metrics about the input SAM files, output BAM files, and deduplication step can be found under the SAM_Processing directory. Note that a list of finished BAM files is **not** generated from SAM_Processing. However, [Coverage_Mapping](https://github.com/MorrellLAB/sequence_handling/wiki/Coverage_Mapping) and [Indel_Realignment](https://github.com/MorrellLAB/sequence_handling/wiki/Indel_Realignment) do not require a list of samples, but rather the file path to the directory containing the finished BAM samples.

For processing with SAMtools (not Picard), a reference genome is necessary. If your reference genome is not indexed, SAM_Processing generates an index file for the reference genome in the same directory as the reference genome. Please make sure you have write permissions for said directory. After indexing SAM_Processing will exit, so you will need to run SAM_Processing again to process SAM files.

After running SAM_Processing, there are three options for further processing.

1. [Quality_Assessment](https://github.com/MorrellLAB/sequence_handling/wiki/Quality_Assessment) can be used for more complete quality assurance. 
2. [Coverage_Mapping](https://github.com/MorrellLab/sequence_handling/wiki/Coverage_Mapping) can be used to generate a coverage map for each BAM file.
3. [Indel_Realignment](https://github.com/MorrellLab/sequence_handling/wiki/Indel_Realignment) can be used to realign reads near insertions and deletions.

### Dependencies

SAM_Processing depends on [Picard](http://broadinstitute.github.io/picard/) (which depends on [Java](https://www.java.com/en/)) or [SAMTools](http://www.htslib.org/) for all processing needs as well as [SAMTools](http://www.htslib.org/) for generating the alignment statistics. In addition, [PBS](http://www.pbsworks.com/) and [GNU Parallel](http://www.gnu.org/software/parallel/) are required for basic operation.

#### Next: [Coverage_Mapping](https://github.com/MorrellLab/sequence_handling/wiki/Coverage_Mapping) or [Indel_Realignment](https://github.com/MorrellLab/sequence_handling/wiki/Indel_Realignment)