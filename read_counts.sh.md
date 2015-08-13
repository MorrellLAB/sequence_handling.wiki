# `read_counts.sh`

### Basic Usage

The `read_counts.sh` script counts read numbers for each sample within a list of samples. It uses [_Bioawk_](https://github.com/lh3/bioawk), an extension of [_AWK_](https://en.wikipedia.org/wiki/AWK), to achieve this task. To run `read_counts.sh`, you would type:

```shell
./read_counts.sh
```

This will display a usage message describing the arguments for `read_counts.sh`

### Arguments

The following are a list of arguments and functions for each argument for `read_counts.sh`

| Argument | Function |
| -------- | -------- |
| `Sample Info` | A list of samples for `read_counts.sh` to work with |
| `Outdirectory` | The directory where the final file should be placed |

All arguments must be passed in this order for `read_counts.sh` to work. For example, say this script is in the directory `~/sequence_handling`, the file list was in the directory `home` directory, the sample list was called 'sample_list.txt', and we wanted the output file to be placed in our current directory, `~/sequence_handling`. To run this script, we would type:

```shell
./sequence_handling ~/sample_list.txt .
```

This script will understand that the '.' means 'current directory'

### Output

`read_counts.sh` will output the read counts for each sample in a single text file.

### Dependencies

`read_counts.sh` depends on _Bioawk_ to run. _Bioawk_ is available for free from GitHub. Using [`installer.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/installer.sh) with the `bioawk` argument will download and install _Bioawk_.

#### Next: [`Assess_Quality.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/Assess_Quality.sh)
