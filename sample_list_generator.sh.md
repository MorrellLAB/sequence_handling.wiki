# `sample_list_generator.sh`

### Basic Usage

The `sample_list_generator.sh` script creates a list of files with the same file extension to be submitted to another script within this repository. It will search through a directory and all of its subdirectories and find all files with a given extension. To run `sample_list_generator.sh`, you would type:

```shell
./sample_list_generator.sh
```

This will display a usage message describing the arguments for `sample_list_generator.sh`

### Arguments

The following are the arguments and functions of each argument for `sample_list_generator.sh`:

| Argument | Function |
| -------- | -------- |
| `File Extension` | The file extension to be looking for (ex. .fastq.gz, .txt.gz) |
| `Reads Directory` | The directory or root directory where the samples or subdirectories containing samples are |
| `Outdirectory` | The directory where the list should be placed, this should **NOT** be the same as the reads directory |
| `Outfile Name` | The full name of the list (ex. 'sample_list.txt') |

All arguments must be passed in this order for `sample_list_generator.sh` to work. For example, say the file extension is 'fastq.gz' the samples are located within a directory at `~/sample_directory`, the list should go into our `home` directory, and it should be called 'sample_list.txt'; we would call `sample_list_genertor.sh` by typing:

```shell
./sample_list_generator.sh .fastq.gz ~/sample_directory ~ sample_list.txt
```

### Output

`sample_list_generator.sh` will output a text file with the full path to a batch of samples given a certain extension.

### Dependencies

`sample_list_generator` has no external dependencies. This script relies on the `find` and `sort` commands built into Unix-like operating systems.

#### Next: [`read_counts.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/read_counts.sh)
