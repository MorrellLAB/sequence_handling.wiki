### List-based Batch Submission

Most of the handlers in this repository depend on the user providing lists of samples that they would like to work with rather than addressing the files directly. We use batch submission because piping one sample through this workflow can take over 12 hours of runtime. Traditionally, we would have one workflow per sample. However, this drastically increases the chance for mistakes due to mistyping. Batch submission should reduce the number of mistakes made by processing all samples at once using only one data entry step.

List-based batch submission allows the workflow to run on multiple samples at once, but be selective about which samples are being used. Sometimes, one may need only certain samples within a group of samples to be run. Rather than move reads around, which is lengthy and cumbersome, utilizing a list tells our workflow exactly which samples should be piped through. An example is shown below:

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

The [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh) script will generate a compatible list for all samples of a given extension within a directory tree. Also, most handlers included here will output a list of finished samples to be used for the next handler in the pipeline.

### Parallel Processing

This repository has a heavy dependency on [GNU Parallel](http://www.gnu.org/software/parallel/); all of the handlers in this repository utilize GNU Parallel to speed the processing of multiple samples. While this speeds processing, be aware that: **standard laptops, tablets, and desktop computers may not be appropriate.** The handlers in the repository are most appropriate for use on supercomputers; this repository was designed with the [Minnesota Supercomputing Institute](http://www.msi.umn.edu) (MSI) in mind.

### Running `sequence_handling` on MSI

MSI's resources make extensive use of a module system, in which software is installed and maintained by MSI and users can call upon modules as they need. These handlers are designed to call upon modules whenever possible, however some dependencies are not available through MSI. Please check the [dependencies page](https://github.com/MorrellLAB/sequence_handling/wiki/Dependencies) to see which programs are necessary for which handlers.

If you are running these handlers on a system other than an MSI cluster, check your system for the presence of the above dependencies.