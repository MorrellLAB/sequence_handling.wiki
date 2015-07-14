# `read_mapping_start.sh`

### Basic Usage

The `read_mapping_start.sh` script's main function is to start a series of QSub job submissions to the [_Portable Batch System_](http://www.pbsworks.com/) job scheduler for read mapping using the [_Burrows Wheeler Aligner_](http://bio-bwa.sourceforge.net/) (BWA). It can also index a Fasta file using BWA. To run `read_mapping_start.sh`, you would type:

```shell
./read_mapping_start.sh
```

This will display a usage message describing the arguments for `read_mapping_start.sh`

### Arguments

There are two subroutines for `read_mapping_start.sh`: `map` and `index`. As such, the argument lists have been broke up into these two subroutines.

| Mapping Argument | Function |
| -------- | -------- |
| `map` | Start the read mapping process using BWA |
| `Scratch` | A directory to put the finished SAM files from BWA |
| `Reference Genome` | The genome to base the read mapping off of. The genome **must** be indexed before read mapping can happen |
| `Sample Info` | A list of samples for `read_mapping_start.sh` to work with |
| `Email` | An email address for the QSub scheduler to notify you of starts, ends, and abortions for each read mapping |


| Indexing Argument | Function |
| ----------------- | -------- |
| `Index` | Start the indexing process using BWA |
| `Reference Genome` | The genome to be indexed, must be in Fasta format |
| `Email` | An email address for the QSub scheduler to notify you of starts, ends, and abortions for indexing |
