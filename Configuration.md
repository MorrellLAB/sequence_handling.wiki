### The Configuration File
All of the handlers in sequence handling rely on the information stored in the config file. To edit the config file, open it in your favorite text editor such as [vim](http://www.vim.org/) or [Sublime Text](https://www.sublimetext.com/). Follow the instructions in the config file to insert all the relevant information. 

### Common Variables

These are parameters that are used by multiple handlers.

| Variable | Function | Handlers |
| -------------- | ------- | ---------- |
| RAW_SAMPLES | The list of raw samples to be processed, which can be generated using [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh). This should be a plain text file with one file path per line. | Quality_Assessment |
| OUT_DIR | The output directory for all results and intermediate files. Final directory structure will look like ${OUT_DIR}/Handler. | All |
| PROJECT | A name for the current project. This is used to name the batch submissions. | All |
| EMAIL | An email to receive notifications when a batch submission begins execution, finishes, or is cancelled. | All |
| PLATFORM | The sequencing platform from the FASTQ files. Choose from `sanger`, `illumina`, `solexa`, or `phred`. | Adapter Trimming |
| REF_GEN | The reference genome for your samples. All samples to be processed must use the same reference genome. | Read Mapping |
| BAM_SAMPLES | Like RAW_SAMPLES, but for BAM files. | Coverage Mapping, Indel Realignment |

### Quality_Assessment

| Variable | Function |
| -------- | -------- |
| QA_QSUB | QSub settings for batch submission. Recommended settings are "mem=4000mb,nodes=1:ppn=4,walltime=6:00:00". |

### Read_Depths