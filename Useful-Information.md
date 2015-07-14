# Useful Information

### List-based Batch Submission

Most of the scripts in this repository depend lists of samples to be sent in as input rather than the samples themselves. This allows for a form of selective batch submission for all jobs. We use batch submission as piping one sample alone through this workflow can take over 12 hours to completely run and most sequence handling jobs are not dealing with one sample. Running one sample at a time willincrease the amount of time to run this workflow drastically. Traditionally, we get around this by having one workflow per sample. However, this drastically increases the chance for mistakes to be made via simple mistyping. The batch submission allows for the chance of those mistakes to be drastically reduced.

List-based batch submission allows the workflow to run on multiple samples at once, but be selective about which samples are being used. Sometimes, one may need only certain samples within a group of samples to be run; rather than move reads around, which are large and cumbersome to move, utilizing a list tells our workflow exactly which samples should be piped through our workflow. An example is shown below:

```shell
/home/path_to_sample/sample_001_R1.fastq.gz
/home/path_to_sample/sample_001_R2.fastq.gz
/home/path_to_sample/sample_003_R1.fastq.gz
/home/path_to_sample/sample_003_R2.fastq.gz
```

There could be other samples within the `path_to_sample` directory, but because only samples 001 and 003 were specified, they are the only ones to be worked on. Utilizing lists can also allow for samples in multiple directories to be used:

```shell
/home/path_to_sample/sample_001_R1.fastq.gz
/home/path_to_sample/sample_001_R2.fastq.gz
/home/sample_directory/sample_A1_R1.fastq.gz
/home/sample_directory/sample_A1_R2.fastq.gz
```

The lists are simple text files that meet the following specificaitons:
 - The list should have the full path to each sample, thus allowing the files and scripts to be located anywhere in the storage space and still run
 - All samples should have the same extension
 - Forward and reverse reads should be named in similar ways with few differences to tell the two apart
 - The list should consist of a single column

The [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh) script will generate a compatible list for all samples of a given extension within a directory tree. Furthermore, most scripts themselves will output a list of finished samples to be used for the next script in the pipeline.

### Parallel Processing

This repository has a heavy dependency on [_GNU Parallel_](http://www.gnu.org/software/parallel/); over half of the scripts in this repository utilize _GNU Parallel_ to speed up the number of samples being worked on at any given time. By running multiple samples at once, the total amount of time to run all samples through this workflow decreases drastically. As such, this repository also has a farily large requirement for computing power: **everyday laptops, tablets, and workstations will not work with this a majority of the scripts in this repository without massive slow downs or complete system crashes.** We recommend using resources provided by a supercomputer for running the scripts in this repository; this repository was designed with the [Minnesota Supercomputing Institute](http://www.msi.umn.edu) (MSI) in mind.

### Running These Scripts on MSI

MSI's resources make extensive use of a module system, in which software is installed and maintained by MSI and users can call upon modules as they need. These scripts are designed to call upon modules whenever possible, however some dependencies are not available through MSI. These dependencies are:

 - [_Seqqs_](https://github.com/morrelllab.seqqs)
 - [_Sickle_](https://github.com/vsbuffalo/sickle)
 - [_Scythe_](https://github.com/vsbuffalo/scythe)
 - and [_Bioawk_](https://github.com/lh3/bioawk)

The [`installer.sh`](https://github.com/MorrellLab/sequence_handling/wiki/installer.sh) script can download and install of these dependencies automatically.

If you are using these scripts somewhere other than MSI's resources, please check with your system to see which software is made available by your system, how software packages are called by your system, and what other software you need to install separately.

#### Next: [_Shell Scripts_](https://github.com/MorrellLab/sequence_handling/wiki/Shell-Scripts)
