### List-based Batch Submission

Most of the handlers in this repository depend on the user providing lists of samples that they would like to work with rather than addressing the files directly. This allows for selective batch submission for all jobs. We use batch submission because piping one sample through this workflow can take over 12 hours of runtime. Most sequence handling jobs are not dealing with one sample. Running one sample at a time will drastically increase the amount of time to runtime for this workflow. Traditionally, we get around this by having one workflow per sample. However, this drastically increases the chance for mistakes due to mistyping. Batch submission should reduce the number of simple mistakes made.

List-based batch submission allows the workflow to run on multiple samples at once, but be selective about which samples are being used. Sometimes, one may need only certain samples within a group of samples to be run; rather than move reads around, which are large and cumbersome to move, utilizing a list tells our workflow exactly which samples should be piped through our workflow. An example is shown below:

```shell
/home/path_to_sample/sample_001_R1.fastq.gz
/home/path_to_sample/sample_001_R2.fastq.gz
/home/path_to_sample/sample_003_R1.fastq.gz
/home/path_to_sample/sample_003_R2.fastq.gz
```

There could be other samples within the `path_to_sample` directory, but because only samples 001 and 003 were specified, they are the only files that will be processed. Utilizing lists can also allow for samples in multiple directories to be used:

```shell
/home/path_to_sample/sample_001_R1.fastq.gz
/home/path_to_sample/sample_001_R2.fastq.gz
/home/sample_directory/sample_A1_R1.fastq.gz
/home/sample_directory/sample_A1_R2.fastq.gz
```

The lists are simple text files that meet the following specifications:
 - The list should have the full path to each sample, thus allowing the files and handlers to be located anywhere in the storage space
 - All samples should have the same extension
 - Forward and reverse reads should be named in a similar manner
 - The list should consist of a single column

The [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh) script will generate a compatible list for all samples of a given extension within a directory tree. Also, most handlers included here will output a list of finished samples to be used for the next script in the pipeline.

### Parallel Processing

This repository has a heavy dependency on [_GNU Parallel_](http://www.gnu.org/software/parallel/); all of the handlers in this repository utilize _GNU Parallel_ to speed the processing of multiple samples. While this speeds processing, be aware that: **standard laptops, tablets, and <!--workstations--> desktop computers may not be appropriate.** The handlers in the repository are most appropriate for use on supercomputer for running the handlers in this repository; this repository was designed with the [Minnesota Supercomputing Institute](http://www.msi.umn.edu) (MSI) in mind.

### Running `sequence_handling` on MSI

MSI's resources make extensive use of a module system, in which software is installed and maintained by MSI and users can call upon modules as they need. These handlers are designed to call upon modules whenever possible, however some dependencies are not available through MSI. Please check each handler to see which are needed. <!--These dependencies are:

 - [_Seqqs_](https://github.com/morrelllab.seqqs)
 - [_Sickle_](https://github.com/najoshi/sickle.git)
 - [_Scythe_](https://github.com/vsbuffalo/scythe)
 - and [_Bioawk_](https://github.com/lh3/bioawk)

The [`installer.sh`](https://github.com/MorrellLab/sequence_handling/wiki/installer.sh) script can download and install these dependencies automatically.

If you are running these handlers on system other than an MSI cluster, check your system for the presence of the above depedencies

#### Next: [_Shell Scripts_](https://github.com/MorrellLab/sequence_handling/wiki/Shell-Scripts)
-->

