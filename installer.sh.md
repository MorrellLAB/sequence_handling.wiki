# `installer.sh`


### Basic Usage

The `installer.sh` installs some of the dependencies for the other scripts. Specifically, `installer.sh` can install:
 - [_Seqqs_](https://github.com/morrelllab.seqqs)
 - [_Sickle_](https://github.com/vsbuffalo/sickle)
 - [_Scythe_](https://github.com/vsbuffalo/scythe)
 - [_Bioawk_](https://github.com/lh3/bioawk)
 - [_SAMTools_](http://www.htslib.org/)
 - and [_R_](http://cran.r-project.org/)

To run `installer.sh`, you would type:

```shell
./installer.sh
```

This will display a usage message describing the arguments for `installer.sh`

### Arguments

The following are the arguments and functions of each argument for `installer.sh`:

| Argument | Function |
| -------- | -------- |
| `install` | Installs _Seqqs_, _Sickle_, and _Scythe_ from GitHub |
| `bioawk` | Installs _Bioawk_ from GitHub |
| `samtools` | Installs _SAMTools_ and _htslib_ from GitHub |
| `R` | Installs _R_ from CRAN |

Only one argument may be passed at a time. For example, to use `installer.sh` to install both _Bioawk_ and _SAMTools_, you would have to type:

```shell
./installer.sh bioawk

./installer.sh samtools
```

### Dependencies

`installer.sh` depends on [_Git_](http://www.git-scm.com/) to download _Seqqs_, _Sickle_, _Scythe_, _Bioawk, and _SAMTools_. No GitHub account is required, as each of these is a public repository. [_Wget_](http://www.gnu.org/software/wget/) is used to download _R_. `installer.sh` requires the [_GNU Compiler Collection_](https://gcc.gnu.org/) (GCC), and [_GNU Make_](http://www.gnu.org/software/make/) to build and install each of these programs. Mac users will need to install _Wget_ separately and both Mac and Linux users will need to install Git.

#### Next [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh)
