| Dependency | Version | Handlers |
| ---------- | ------- | -------- |
| [Bioawk](https://github.com/lh3/bioawk) | v1.0 | Not-yet implemented |
| [Seqqs](https://github.com/vsbuffalo/seqqs) | Commit [`3d05375`](https://github.com/vsbuffalo/seqqs/commit/3d05375004c26c29b15e390c7cd904da8dc3d78c) | Quality_Trimming |
| [Sickle](https://github.com/najoshi/sickle) | v1.33 | Quality_Trimming |
| [Scythe](https://github.com/vsbuffalo/scythe) | Commit [`20d3cff`](https://github.com/vsbuffalo/scythe/commit/20d3cff7d7f483bd779aff75f861e93708c0a2b5) | Adapter_Trimming |
| [SAMTools](http://www.htslib.org/) | 0.1.18 | SAM_Processing (SAMtools and Picard) |
| [R](http://cran.r-project.org/) | 3.1.1 | Quality_Trimming, Coverage_Mapping |
| [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) | 0.11.2 | Quality_Assessment |
| [Portable Batch System (PBS)](http://www.pbsworks.com/) | 4.2.9 | All Handlers|
| [GNU Parallel](http://www.gnu.org/software/parallel/) | 20141122 | Quality_Assessment, Read_Depths, Adapter_Trimming, Quality_Trimming, SAM_Processing (SAMtools), Coverage_Mapping |
| [Burrows-Wheeler Aligner (BWA)](http://bio-bwa.sourceforge.net/) | 0.7.12 | Read_Mapping|
| [Picard](http://broadinstitute.github.io/picard/) | 2.1.1 | SAM_Processing (Picard)|
| [Java](https://www.java.com/en/) | 1.8 | SAM_Processing (Picard), Indel_Realignment |
| [Bedtools](https://github.com/arq5x/bedtools2/releases/tag/v2.23.0) | 2.23.0 | Coverage_Mapping |
| [GATK](https://www.broadinstitute.org/gatk/) | 3.3.0 | Indel_Realignment  |

Note: later versions of SAMtools (1.3 was tested) will **not** work with sequence handling.

#### Next: [FAQ and Troubleshooting](https://github.com/MorrellLAB/sequence_handling/wiki/FAQ)
#### Or if you want to jump straight to running the program, step one is [Quality_Assessment](https://github.com/MorrellLAB/sequence_handling/wiki/quality_assessment).