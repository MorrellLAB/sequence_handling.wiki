### Basic Usage

The `sample_list_generator.sh` script creates a list of files with the same file extension to be submitted to another script within this repository. It will search through a directory and all of its subdirectories and find all files with a given extension. To run `sample_list_generator.sh` (while within the directory containing `sample_list_generator.sh`), you would type:

```shell
./sample_list_generator.sh file_ext reads_dir out_dir out_name 
```

Simply typing `./sample_list_generator.sh` will display a usage message describing the arguments for `sample_list_generator.sh`.

### Arguments

| Argument | Function |
| -------- | -------- |
| `file_ext` | The file extension to look for (example: .fastq.gz, .txt.gz). |
| `reads_dir` | The directory or root directory where the samples or subdirectories containing samples are. |
| `out_dir` | The directory where the list should be placed. |
| `out_name` | The full name of the list (example: 'sample_list.txt'). |

All arguments must be passed in this order for `sample_list_generator.sh` to work. For example, say the file extension is 'fastq.gz' the samples are located within a directory at `~/sample_directory`, the list should go into our `home` directory, and it should be called 'sample_list.txt'; we would call `sample_list_genertor.sh` by typing:

```shell
./sample_list_generator.sh .fastq.gz ~/sample_directory ~ sample_list.txt
```

### Output

`sample_list_generator.sh` will output a text file which contains one full path to a sample per line.

### Dependencies

`sample_list_generator` has no external dependencies. This script relies on the `find` and `sort` commands built into Unix-like operating systems.

#### Next: [Dependencies](https://github.com/MorrellLAB/sequence_handling/wiki/dependencies)
#### Or if you want to jump straight to running the program, step one is [Quality_Assessment](https://github.com/MorrellLAB/sequence_handling/wiki/quality_assessment).
