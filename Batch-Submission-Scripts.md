# *Batch Submission Scripts*

The *batch submission scripts* in this repository are designed to be submitted to a job scheduler, such as the [_Portable Batch System_](http://www.pbsworks.com/) (PBS). That means that rather than running these scripts and passing arguments on the command line, like the [*shell scripts*](https://github.com/MorrellLab/sequence_handling/wiki/Shell-Scripts), they have their arguments hard-coded into them and are run differently. Using the `Assess_Quality.sh` script as an example, submitting this script using PBS would use the following command:

```shell
qsub Assess_Quality.sh
```

All usage information is stored within the scripts themselves rather than displayed on the command line. To see the usage information and define the variables, please open the script in your favourite text editor, such as [_Vim_](http://www.vim.org), [_Sublime Text_](http://www.sublimetext.com), and [_Visual Studio Code_](http://code.visualstudio.com). When opened, you will see the following sections: the header, usage information, variable definitions, and code.

The header is the first 12 lines within each of the *batch submission scripts*. In `Assess_Quality.sh`, the header looks like this:

```shell
#!/bin/sh

#PBS -l mem=4000mb,nodes=1:ppn=4,walltime=6:00:00
#PBS -m abe
#PBS -M user@example.com
#PBS -q lab

set -e
set -u
set -o pipefail

module load parallel
```

This section defines the interpreter to be used by the script, the information for PBS, tells the script how to exit if an error is reached, and, on [MSI's](http://www.msi.umn.edu) systems, enables use of [_GNU Parallel_](http://www.gnu.org/software/parallel/). For most users, the only thing that will need to be changed is the line that says

```shell
#PBS -M user@example.com
```

Changing the `user@example.com` to an actual email address will let PBS notify you when the script starts and ends.

The usage information is a large chunk of text with each line beginning with a '`#`'. This section will go through each variable that needs to be defined, what line the variable is located on, and what the definition should look like. In `Assess_Quality.sh`, one section of the usage information, lines 17 through 19, looks like this:

```shell
#   Add the full file path to list of samples on the 'SAMPLE_INFO' field on line 35
#       This should look like:
#           SAMPLE_INFO=${HOME}/Directory/list.txt
```

This tells the user how the `SAMPLE_INFO` variable should be defined and that the definition is on line 35. To tell the script where the list of samples is, you would define it on line 35, which is which the other variable definitions. The code is located at the bottom of the script and generally does not need to be modified.

The following scripts in this repository are *batch submission scripts*:
 - [`Assess_Quality.sh`](https://github.com/MorrellLab/sequence_handling/wiki/Assess_Quality.sh)
 - [`Read_Depts.sh`](https://github.com/MorrellLab/sequence_handling/wiki/Read_Depths.sh)
 - [`Quality_Trimming.sh`](https://github.com/MorrellLab/sequence_handling/wiki/Quality_Trimming.sh)
 - [`SAM_Processing_SAMTools.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/SAM_Processing)
 - [`SAM_Processing_Picard.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/SAM_Processing)
 - [`Coverage_Map.sh`](https://github.com/MorrellLab/sequence_handling/wiki/Coverage_Map.sh)
 - [`Plot_Coverage.sh`](https://github.com/MorrellLab/sequence_handling/wiki/Plot_Coverage.sh)

#### Next: [Recommended Workflow](https://github.com/MorrellLAB/sequence_handling/wiki/Recommended_Workflow)
