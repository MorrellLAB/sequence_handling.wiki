| Dependency | Version | Handlers |
| ---------- | ------- | -------- |
| [Bedtools](https://github.com/arq5x/bedtools2/releases) | 2.17.0 | Coverage_Mapping |
| [Burrows-Wheeler Aligner (BWA)](http://bio-bwa.sourceforge.net/) | 0.7.15 | Read_Mapping|
| [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) | 0.11.5 | Quality_Assessment |
| [Fastx Toolkit](http://hannonlab.cshl.edu/fastx_toolkit/) | 0.0.14 | GBS Demultiplexing |
| [GATK](https://www.broadinstitute.org/gatk/) | 3.3.0 | Indel_Realignment  |
| [GNU Parallel](http://www.gnu.org/software/parallel/) | 20160822 | Quality_Assessment, Read_Depths, Adapter_Trimming, Quality_Trimming, SAM_Processing (SAMtools), Coverage_Mapping |
| [Java](https://www.java.com/en/) | 1.8 | SAM_Processing (Picard), Indel_Realignment |
| [Picard](http://broadinstitute.github.io/picard/) | 2.1.1 | SAM_Processing (Picard)|
| [Portable Batch System (PBS)](http://www.pbsworks.com/) | 4.2.9 | All Handlers|
| [R](http://cran.r-project.org/) | 3.3.1 | Quality_Trimming, Coverage_Mapping |
| [SAMTools](http://www.htslib.org/) | 1.3.1 | SAM_Processing (SAMtools and Picard) |
| [Scythe](https://github.com/vsbuffalo/scythe) | Commit [`20d3cff`](https://github.com/vsbuffalo/scythe/commit/20d3cff7d7f483bd779aff75f861e93708c0a2b5) | Adapter_Trimming |
| [Seqqs](https://github.com/vsbuffalo/seqqs) | Commit [`3d05375`](https://github.com/vsbuffalo/seqqs/commit/3d05375004c26c29b15e390c7cd904da8dc3d78c) | Quality_Trimming |
| [Sickle](https://github.com/najoshi/sickle) | 1.33 | Quality_Trimming |

#### Next: [FAQ and Troubleshooting](https://github.com/MorrellLAB/sequence_handling/wiki/FAQ)
#### Or if you want to jump straight to running the program, step one is [Quality_Assessment](https://github.com/MorrellLAB/sequence_handling/wiki/quality_assessment).