| Dependency | Version | Handlers |
| ---------- | ------- | -------- |
| [BCFtools](https://samtools.github.io/bcftools/bcftools.html) | 0.2.0 | Variant_Analysis |
| [Bedtools](https://github.com/arq5x/bedtools2/releases) | 2.17.0 | Coverage_Mapping |
| [Burrows-Wheeler Aligner (BWA)](http://bio-bwa.sourceforge.net/) | 0.7.15 | Read_Mapping|
| [Enthought Python Distribution](https://www.enthought.com/product/enthought-python-distribution/) | 1.5.2 | Variant_Analysis |
| [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) | 0.11.5 | Quality_Assessment |
| [Fastx Toolkit](http://hannonlab.cshl.edu/fastx_toolkit/) | 0.0.14 | GBS Demultiplexing |
| [GATK](https://www.broadinstitute.org/gatk/) | 3.8.0 | Haplotype_Caller, Genotype_GVCFs, Variant_Recalibrator |
| [GNU Parallel](http://www.gnu.org/software/parallel/) | 20160822 | Quality_Assessment, Adapter_Trimming, Quality_Trimming, SAM_Processing (SAMtools), Coverage_Mapping, Create_HC_Subset, Variant_Recalibrator, Variant_Analysis |
| [Java](https://www.java.com/en/) | 1.8 | SAM_Processing (Picard), Haplotype_Caller, Genotype_GVCFs, Variant_Recalibrator |
| [molpopgen](https://github.com/molpopgen/analysis) | Commit [`b5ee78e`](https://github.com/molpopgen/analysis/commit/b5ee78e8c9276273ccaba08e2d931e4b95b39834) | Variant_Analysis |
| [Picard](http://broadinstitute.github.io/picard/) | 2.9.0 | SAM_Processing (Picard), all GATK handlers (only if the reference is missing a dictionary file) |
| [Portable Batch System (PBS)](http://www.pbsworks.com/) | 4.2.9 | All Handlers|
| [Python](https://www.python.org/) | 3.6.1 | Create_HC_Subset, Variant_Recalibrator, Variant_Filtering, Variant_Analysis |
| [R](http://cran.r-project.org/) | 3.3.1 | Quality_Trimming, Coverage_Mapping, Create_HC_Subset, Variant_Filtering |
| [Riss-util](http://msi-riss.readthedocs.io/en/latest/software/riss_util.html) | 1.0 | Quality_Assessment |
| [SAMTools](http://www.htslib.org/) | 1.3.1 | SAM_Processing (SAMtools and Picard) |
| [Scythe](https://github.com/vsbuffalo/scythe) | Commit [`20d3cff`](https://github.com/vsbuffalo/scythe/commit/20d3cff7d7f483bd779aff75f861e93708c0a2b5) | Adapter_Trimming |
| [Seqqs](https://github.com/vsbuffalo/seqqs) | Commit [`3d05375`](https://github.com/vsbuffalo/seqqs/commit/3d05375004c26c29b15e390c7cd904da8dc3d78c) | Quality_Trimming |
| [Sickle](https://github.com/najoshi/sickle) | 1.33 | Quality_Trimming |
| [TeX Live](https://www.tug.org/texlive/) | 20131202 | Variant_Analysis |
| [VCFtools](https://vcftools.github.io/man_latest.html) | 0.1.14 | Create_HC_Subset, Variant_Recalibrator, Variant_Filtering, Variant_Analysis |
| [vcflib](https://github.com/vcflib/vcflib) | 1.0.0 | Create_HC_Subset, Variant_Filtering, Variant_Analysis |


If running `sequence_handling` on the [Minnesota Supercomputing Institute](http://www.msi.umn.edu/), all dependencies are already installed with the correct version. Make sure that every line that starts with `module load` at the bottom of the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration) is uncommented and that you have access to the Morrell Lab modules. To gain access to the Morrell Lab modules, please run the following command on the login host:
```shell
echo export MODULEPATH=/panfs/roc/groups/9/morrellp/public/Modules:'$MODULEPATH' >> ~/.bash
```