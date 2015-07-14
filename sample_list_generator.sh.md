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
