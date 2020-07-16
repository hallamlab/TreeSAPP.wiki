# Overview

TreeSAPP comes bundled with a core set of reference packages. Many of these were created using sequences from public repositories such as from [TIGRFAM](http://tigrfams.jcvi.org/cgi-bin/index.cgi), [EggNOG v5.0](http://eggnog5.embl.de/#/app/home), and [FunGene](http://fungene.cme.msu.edu/). As the community continually discovers new lineages of life, however, these reference packages will inevitably become outdated.

TreeSAPP has a module for updating reference packages with new homologous sequences, called `treesapp update`, that will be the topic of this tutorial.

***

# Workflow description

`treesapp update` is the only method for updating reference packages i.e., adding classified sequences to an existing reference package. It requires the output from `treesapp assign`, specifically a FASTA file containing classified sequences and the classification table, and a reference package to update.  
From the set of classified sequences `treesapp update` will identify those that are sufficiently novel based on sequence similarity<sup>[1](#notes)</sup>. This threhsold is parsed from the reference package (the 'pid' attribute) but can be changed using the `-p/--similarity` argument. The novel sequences will then be passed to `treesapp create` along with the original reference sequences. Unless the `--resolve` flag is used all of the original reference sequences will be retained in the updated reference package.

# Usage



## Alternative taxonomic lineage sources

## Resolving a reference package

# Example

# Notes

1. There are plans to leverage the evolutionary distances between each qeury sequence and its most closely related reference sequence(s) rather than clustering with UCLUST.
