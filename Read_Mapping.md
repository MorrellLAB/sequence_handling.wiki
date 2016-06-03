### Basic Usage

Read_Mapping starts a task array of QSub job submissions to the [Portable Batch System](http://www.pbsworks.com/) job scheduler for read mapping using the [Burrows Wheeler Aligner](http://bio-bwa.sourceforge.net/) (BWA). It can also index a Fasta file using BWA. To run Read_Mapping, all common and wrapper-specific variables must be defined within the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). Once the variables have been defined, Read_Mapping can be submitted to a job scheduler with the following command:


```shell
sequence_handling Read_Mapping Config
```

Where `Config` is the full file path to the configuration file.

### Handler-Specific Variables

The following are a list of variables that need to be defined within [`Config`](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). In addition to the handler-specific variables, all common variables must be defined.

| Variable | Function | Default Value |
| -------- | -------- | ------------- |
| RM_QSUB |  | |
| TRIMMED_LIST |  | |
| FORWARD_TRIMMED |  | |
| REVERSE_TRIMMED |  | |
| SINGLES_TRIMMED |  | |
| THREADS | How many threads we're using. | 1 |
| SEED | Minimum seed length. | 19 |
| WIDTH | Band width. | 100 |
| DROPOFF | Off-diagonal x-dropoff (Z-dropoff). | 100 |
| RE_SEED | Re-seed value. | 1.5 |
| CUTOFF | Cutoff value. | 10000 |
| MATCH | Matching score. | 1 |
| MISMATCH | Mismatch penalty. | 4 |
| GAP | Gap penalty. | 6 |
| EXTENSION | Gap extension penalty. | 1 |
| CLIP | Clipping penalty. | 6 |
| UNPAIRED | Unpaired read penalty. | 9 |
| INTERLEAVED | Is the first input query interleaved? | false |
| THRESHOLD | Minimum threshold. | 30 |
| SECONDARY | Output all alignments and mark as secondary. | false |
| APPEND | Append FastA/Q comments to SAM files. | false |
| HARD | Use hard clipping. | false |
| SPLIT | Mark split hits as secondary. | true |
| VERBOSITY | Verbosity level. Choose from 'disabled', 'errors', 'warnings', 'all', or 'debug'. | 'all' |

### Output

If your reference genome is not indexed, Read_Mapping generates an index file for the reference genome in the same directory as the reference genome. Please make sure you have write permissions for said directory.

Read_Mapping also generates aligned SAM files for each sample. These SAM files have the '@SQ', '@RG', and '@PG' headers included in them. The '@HD' header is **not** generated from this process.

A list of files is **not** generated from Read_Mapping. However, [SAM_Processing](https://github.com/MorrellLAB/sequence_handling/wiki/SAM_Processing) does not require a sample list, only a directory containing all the samples to be processed.

### Dependencies

Read_Mapping depends on the [Burrows Wheeler Aligner](http://bio-bwa.sourceforge.net/) and the [Portable Batch System](http://www.pbsworks.com/) to run. If you want to use a different job scheduler or read mapper, you will need to modify this script extensively.

#### Next: [SAM_Processing](https://github.com/MorrellLAB/sequence_handling/wiki/SAM_Processing)
