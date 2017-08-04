# Getting Started

This repository contains scripts, called handlers, that automate the process of taking raw FastQ files through trimming, read mapping, and deduplication steps to create finished BAM files.

To set up `sequence_handling`, open a terminal and type:

```shell
git clone https://github.com/MorrellLab/sequence_handling.git
```

If you don't have Git installed, you can go to [the repository on GitHub](https://github.com/MorrellLab/sequence_handling) and select `Download ZIP` on the right-hand side. No GitHub account is required for downloading through either method.

To see usage information about `sequence_handling`, go into the sequence handling directory 

```shell
cd sequence_handling
```

and run:

```shell
./sequence_handling
```

### Parallel Processing

This repository has a heavy dependency on [GNU Parallel](http://www.gnu.org/software/parallel/); most of the handlers use GNU Parallel to speed the processing of multiple samples. While this speeds processing, be aware that: **standard laptops, tablets, and desktop computers may not be appropriate.** The handlers in the repository are most appropriate for use on supercomputers; this repository was designed with the [Minnesota Supercomputing Institute](http://www.msi.umn.edu) (MSI) in mind.

### Running `sequence_handling` on MSI

MSI's resources make extensive use of a module system, in which software is installed and maintained by MSI and users can call upon modules as needed. These handlers are designed to call upon modules whenever possible, however some dependencies are not available through MSI. Please check the [dependencies page](https://github.com/MorrellLAB/sequence_handling/wiki/Dependencies) to see which programs are necessary for which handlers.

If you are running these handlers on a system other than an MSI cluster, check your system for the presence of the above dependencies.

### Next Steps

Take a look at the [recommended workflow](https://github.com/MorrellLAB/sequence_handling/wiki/Recommended_Workflow) to familiarize yourself with the goals of this repository. To begin running the pipeline, you will need to:
1. Install or locate the correct version of each of the [dependencies](https://github.com/MorrellLab/sequence_handling/wiki/Dependencies)
2. Create a list of your raw samples using [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh)
3. Fill out a [configuration](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration) file for your project