# Overview

Genome assemblies are lossy. Whenever you assemble a (meta)genome from reads, the abundance information is effectively lost, even if it is noted in the FASTA headers by some assemblers. One way to recover these read-level abundances is by aligning the reads back to the contigs and calculating the number of reads that mapped to each. One can go a step further still and use relative abundance normalization measures popular in transcriptomics, such as fragments per kilobase per million mappable reads (FPKM) or transcripts per million (TPM)<sup>[1](#references)</sup>.

TreeSAPP's subcommand `abundance` is capable of calculating FPKM or TPM for all classified query sequences. These can be derived from the FASTQ files of multiple different samples. This is only possible when the input contained nucleotide sequences from which ORFs were predicted within the pipeline.

**Supported versions >=0.10.0**

***

# Table of Contents

* [Workflow description](#workflow-description)
* [Usage](#usage)
* [Outputs](#outputs)
* [References](#references)

# Workflow description

The workflow employed by TreeSAPP is relatively simple and common to many bioinformatics pipelines:

1. Collect nucleotide sequences for the classified ORFs.
2. BWA<sup>[2](#references)</sup> creates an index from these nucleotide sequences - this will be the reference database.
3. Align the short reads to the reference database with BWA MEM.
4. Calculate the relative abundance metrics using [samsum](https://github.com/hallamlab/samsum).

# Usage

# Outputs

# References

1. 
2. 