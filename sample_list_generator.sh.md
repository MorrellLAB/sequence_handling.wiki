### Basic Usage

The `sample_list_generator.sh` script creates a list of files with the same file extension. It will search through a directory and find all files with a given extension, then write the full file path into a list that can be used with `sequence_handling` handlers. This script is automatically downloaded when you clone `sequence_handling` and is located at `sequence_handling/HelperScripts/sample_list_generator.sh`.

To run `sample_list_generator.sh` (while within the directory containing `sample_list_generator.sh`), you would type:

```shell
./sample_list_generator.sh [file_extension] [directory] [out_name]
```

Simply typing `./sample_list_generator.sh` will display a usage message describing the arguments for `sample_list_generator.sh`.

### Arguments

| Argument | Function |
| -------- | -------- |
| `file_extension` | The file extension to look for. Examples: .fastq.gz, .sam, .bam |
| `directory` | The full file path to the directory where the samples are located. |
| `out_name` | The full name of the list to be created. Example: sample_list.txt |

All arguments must be passed in this order for `sample_list_generator.sh` to work. For example, if the file extension is '.fastq.gz', the samples are located at `~/sample_directory`, and the list should be called 'sample_list.txt'; we would call `sample_list_genertor.sh` by typing:

```shell
./sample_list_generator.sh .fastq.gz ~/sample_directory sample_list.txt
```
The list will be generated at `~/sample_directory/sample_list.txt`.

### Dependencies

`sample_list_generator` has no external dependencies. This script relies on the `find` and `sort` commands built into Unix-like operating systems.