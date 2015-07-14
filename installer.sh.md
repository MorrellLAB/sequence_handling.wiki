# `installer.sh`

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

This will display a usage message describing the arguments for `installer.sh`. The arguments, and what they do, are:

| Argument | Function |
| -------- | -------- |
| `install` | Installs _Seqqs_, _Sickle_, and _Scythe_ from GitHub |
| `bioawk` | Installs _Bioawk_ from GitHub |
| `samtools` | Installs _SAMTools_ and _htslib_ from GitHub |
| `R` | Installs _R_ from [CRAN](http://cran.r-project.org/) |
