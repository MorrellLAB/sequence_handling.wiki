| Dependency | Version | Handlers |
| ---------- | ------- | -------- |
| [Bedtools](https://github.com/arq5x/bedtools2/releases) | 2.17.0 | Coverage_Mapping |
| [Burrows-Wheeler Aligner (BWA)](http://bio-bwa.sourceforge.net/) | 0.7.15 | Read_Mapping|
| [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) | 0.11.5 | Quality_Assessment |
| [Fastx Toolkit](http://hannonlab.cshl.edu/fastx_toolkit/) | 0.0.14 | GBS Demultiplexing |
| [GATK](https://www.broadinstitute.org/gatk/) | 3.3.0 | None yet |
| [GNU Parallel](http://www.gnu.org/software/parallel/) | 20160822 | Quality_Assessment, Adapter_Trimming, Quality_Trimming, SAM_Processing (SAMtools), Coverage_Mapping |
| [Java](https://www.java.com/en/) | 1.8 | SAM_Processing (Picard) |
| [Picard](http://broadinstitute.github.io/picard/) | 2.9.0 | SAM_Processing (Picard)|
| [Portable Batch System (PBS)](http://www.pbsworks.com/) | 4.2.9 | All Handlers|
| [R](http://cran.r-project.org/) | 3.3.1 | Quality_Trimming, Coverage_Mapping |
| [SAMTools](http://www.htslib.org/) | 1.3.1 | SAM_Processing (SAMtools and Picard) |
| [Scythe](https://github.com/vsbuffalo/scythe) | Commit [`20d3cff`](https://github.com/vsbuffalo/scythe/commit/20d3cff7d7f483bd779aff75f861e93708c0a2b5) | Adapter_Trimming |
| [Seqqs](https://github.com/vsbuffalo/seqqs) | Commit [`3d05375`](https://github.com/vsbuffalo/seqqs/commit/3d05375004c26c29b15e390c7cd904da8dc3d78c) | Quality_Trimming |
| [Sickle](https://github.com/najoshi/sickle) | 1.33 | Quality_Trimming |

If running `sequence_handling` on the [Minnesota Supercomputing Institute](http://www.msi.umn.edu/), all dependencies are already installed with the correct version. Make sure that every line that starts with `module load` at the bottom of the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration) is uncommented and that you have access to the Morrell Lab modules. To gain access to the Morrell Lab modules, please run the following command on the login host:
```shell
echo export MODULEPATH=/panfs/roc/groups/9/morrellp/public/Modules:'$MODULEPATH' >> ~/.bash
```