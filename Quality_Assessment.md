### Basic Usage

The Quality_Assessment handler runs [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) on a list of FastQ, SAM, or BAM samples. FastQC can process any type of FastQ encoding and can handle sample inputs that are gzipped or bzipped. Running Quality_Assessment will produce a HTML document for each sample containing metrics on the sequence quality, sequence length distribution, sequence duplication levels, adapter content, and other base statistics. For more information on these metrics, view the [FastQC documentation](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/).
To run Quality_Assessment, all common and wrapper-specific variables must be defined within the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). Once the variables have been defined, Quality_Assessment can be submitted to a job scheduler with the following command (assuming that you are in the directory containing `sequence_handling`):

```shell
./sequence_handling Quality_Assessment Config
```

Where `Config` is the full file path to the configuration file.

### Handler-Specific Variables

The following are a list of variables that need to be defined within [`Config`](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration). In addition to the handler-specific variables, all common variables must be defined.

| Variable | Function |
| -------- | -------- |
| `QA_QSUB` | QSub settings for batch submission. Recommended settings are `"mem=4000mb,nodes=1:ppn=4,walltime=6:00:00"`. |
| `ALTERNATE_SAMPLES` | Provide an alternate list of FastQ, SAM, or BAM files to be used, rather than `RAW_SAMPLES`. This is only used if you're running Quality_Assessment after another handler call and don't want to run Quality_Assessment on your raw samples. If running Quality_Assessment on raw samples, leave `ALTERNATE_SAMPLES` blank. |

### Output

Quality_Assessment will output a HTML and a zip file for each sample in your raw sample list using [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/). To view the HTML files, open them using your favorite web browser. The zip files are used for the [Read_Depths](https://github.com/MorrellLAB/sequence_handling/wiki/Read_Depths) handler and are not meant to be interpreted by humans. For [MSI](http://www.msi.umn.edu) users, FasterQC will combine all FastQC reports into a single image, `fasterqc.png`. To do this, change into the output directory and run the following commands while logged in to the lab node:

```shell
module load riss_util
fasterqc.pl
```

After Quality_Assessment has completed, a list of FastQC zip files will be generated for use with the [Read_Depths](https://github.com/MorrellLAB/sequence_handling/wiki/Read_Depths) handler. The full file path to this list will be 
```shell
${OUT_DIR}/Quality_Assessment/${PROJECT}_FastQC_ZipFiles.txt
```
where `${OUT_DIR}` and `${PROJECT}` are specified in the [configuration file](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration).

### Dependencies

Quality_Assessment depends on [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/), [PBS](http://www.pbsworks.com/), and [GNU Parallel](http://www.gnu.org/software/parallel/) to run. All of these are available through MSI. For those not on MSI, please download and install these separately or modify the script to work with your tools.

#### Next: [Read_Depths](https://github.com/MorrellLAB/sequence_handling/wiki/Read_Depths)