# *Shell Scripts*

The *shell scripts* in this repository are run directly from the command line and optimized for the [Bourne](https://en.wikipedia.org/wiki/Bourne_shell), [Bourne-Again](https://en.wikipedia.org/wiki/Bash_%28Unix_shell%29), and [Z](https://en.wikipedia.org/wiki/Z_shell) shells. There is no guarantee that these scripts will run in any other shell.

Running these scripts is as simple as typing out the name of the script and any arguments that you are passing it. Each *shell script* will display a useage message describing the arguments that they take if you run them without any arguments. Using the `sample_list_generator.sh` script as an example, to display a usage message for a *shell script*, you would type:

```shell
./sample_list_generator.sh
```

This would then display a message describing each of the arguments. In the case of `sample_list_generator.sh`, there are four: file extension, reads directory, outdirectory, and outfile name.

For example, say our file extension is 'fastq.gz', our reads are in the `~/sample_directory` directory, we want the output to go in our `home` directory, and we want the file to be called 'sample_list.txt'; we would run this script by typing:

```shell
./sample_list_generator.sh .fastq.gz ~/sample_directory ~ sample_list.txt
```

The following scripts in this repository are *shell scripts*:
 - [`installer.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/installer.sh)
 - [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh)
 - [`read_counts.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/read_counts.sh)
 - [`read_mapping_start.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/read_mapping_start.sh)

#### Next: [_Batch Submission Scripts_](https://github.com/MorrellLab/sequence_handling/wiki/Batch-Submission-Scripts)
