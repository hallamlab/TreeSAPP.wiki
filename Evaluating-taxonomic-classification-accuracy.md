# Overview

Clade exclusion analysis is a method for evaluating a software's taxonomic classification performance <sup>[1,2](#references)</sup>. The goal of it is to simulate scenarios where the reference database does not adequately reflect the full diversity of a sample. By starting with a database that at first represents the query sequences, it proceeds by iteratively removing cohesive taxonomic groups (i.e. a clade) from the reference database, classifying query sequences belonging to these clades, then replacing them before carrying on to the next one. These clades often represent not just different taxa of the same rank, but also taxa of different rank. Therefore, clade exclusion analysis allows one to approximate expected classification performances with real data in a controlled experiment.

**Supported versions >=0.9.0**

***

# Table of Contents

* [Workflow description](#workflow-description)
* [Usage](#usage)
* [Outputs](#outputs)
* [References](#references)

# Workflow description

# Usage

Here is the command-line usage and options:
```
usage: treesapp evaluate [-v] [-h] -i INPUT [-o OUTPUT] [--delete]
                         [--trim_align] [-w MIN_SEQ_LENGTH]
                         [-m {prot,dna,rrna}] -r PKG_PATH [PKG_PATH ...]
                         [--accession2taxid ACC_TO_TAXID] [-a ACC_TO_LIN]
                         [--overwrite] [-n NUM_THREADS]
                         [--taxonomic_ranks {domain,phylum,class,order,family,genus,species} [{domain,phylum,class,order,family,genus,species} ...]]
                         [--fresh] [--tool {treesapp,graftm,diamond}]
                         [-l LENGTH]
                         [--stage {continue,lineages,classify,calculate}]

Evaluate classification performance using clade-exclusion analysis.

Required parameters:
  -i INPUT, --fastx_input INPUT
                        An input file containing DNA or protein sequences in
                        either FASTA or FASTQ format
  -r PKG_PATH [PKG_PATH ...], --refpkg_path PKG_PATH [PKG_PATH ...]
                        Path to the reference package pickle (.pkl) file.

Optional options:
  -o OUTPUT, --output OUTPUT
                        Path to an output directory [DEFAULT = ./output/]
  --trim_align          Flag to turn on position masking of the multiple
                        sequence alignment [DEFAULT = False]
  -w MIN_SEQ_LENGTH, --min_seq_length MIN_SEQ_LENGTH
                        minimal sequence length after alignment trimming
                        [DEFAULT = 30]
  -m {prot,dna,rrna}, --molecule {prot,dna,rrna}
                        Type of input sequences (prot = protein; dna =
                        nucleotide [DEFAULT]; rrna = rRNA)
  --taxonomic_ranks {domain,phylum,class,order,family,genus,species} [{domain,phylum,class,order,family,genus,species} ...]
                        A list of the taxonomic ranks (space-separated) to
                        test. [ DEFAULT = class species ]
  --fresh               Recalculate a fresh phylogenetic tree with the target
                        clades removed instead of removing the leaves
                        corresponding to targets from the reference tree.
  --tool {treesapp,graftm,diamond}
                        Classify using one of the tools: treesapp [DEFAULT],
                        graftm, or diamond.
  -l LENGTH, --length LENGTH
                        Arbitrarily slice the input sequences to this length.
                        Useful for testing classification accuracy for
                        fragments.
  --stage {continue,lineages,classify,calculate}
                        The stage(s) for TreeSAPP to execute [DEFAULT =
                        continue]

Taxonomic-lineage arguments:
  --accession2taxid ACC_TO_TAXID
                        Path to an NCBI accession2taxid file for more rapid
                        accession-to-lineage mapping.
  -a ACC_TO_LIN, --accession2lin ACC_TO_LIN
                        Path to a file that maps sequence accessions to
                        taxonomic lineages, possibly made by `treesapp
                        create`...

Miscellaneous options:
  -v, --verbose         Prints a more verbose runtime log
  -h, --help            Show this help message and exit
  --delete              Delete all intermediate files to save disk space.
  --overwrite           overwrites previously processed output folders
  -n NUM_THREADS, --num_procs NUM_THREADS
                        The number of CPU threads or parallel processes to use
                        in various pipeline steps [DEFAULT = 2]
```

# Outputs

# References

1. Brady, A., & Salzberg, S. L. (2009). Phymm and PhymmBL: Metagenomic phylogenetic classification with interpolated Markov models. Nature Methods, 6(9), 673–676. https://doi.org/10.1038/nmeth.1358
2. Peabody, M. A., Van Rossum, T., Lo, R., & Brinkman, F. S. L. (2015). Evaluation of shotgun metagenomics sequence classification methods using in silico and in vitro simulated communities. BMC Bioinformatics, 16(1), 363. https://doi.org/10.1186/s12859-015-0788-5

