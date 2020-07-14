# Introduction

In this tutorial we will cover most of the available modules in TreeSAPP: `create`, `package`, `purity`, `evaluate`, `assign`, and `update`.

The protein family we'll be focusing on is that of the copper-containing membrane-bound monooxygenases. This family contains particulate methane monooxygenase (pMMO) and ammonia monooxygenase (AMO) and we'll be building a reference package for the alpha subunits of these enzymes, PmoA and AmoA, respectively.

# Prerequisites

The tutorial relies on a `singularity` container with a specific version of TreeSAPP installed (0.8.6). Instructions on how to install `singularity` are available on their website at [sylabs.io](https://sylabs.io/guides/3.5/user-guide/quick_start.html#quick-installation-steps). We will be using the latest Singularity Image Format (SIF) file available at: https://cloud.sylabs.io/library/cmorganl/default/treesapp.

Running the tutorial will require approximately 100Mb of disk space.

To get started, create a directory to work in and move into it.
```bash
mkdir ts_tutorial; cd ts_tutorial/
```

Next, download the fasta files we'll be using to create and update our PmoA and AmoA reference package.

```bash
wget https://raw.githubusercontent.com/hallamlab/RefPkgs/master/Nitrogen_metabolism/Nitrification/P_AmoA/TIGR03080.faa
wget https://raw.githubusercontent.com/hallamlab/RefPkgs/master/Nitrogen_metabolism/Nitrification/P_AmoA/ENOG5028JPK_EggNOGv5.faa
```

There are some additional files that we'll use to evaluate the quality of the final reference package as well.
Download these from the TreeSAPP repository.

```bash
wget https://github.com/hallamlab/TreeSAPP/blob/master/dev_utils/TIGRFAM_seed_named.faa
wget https://github.com/hallamlab/TreeSAPP/blob/master/dev_utils/TIGRFAM_info.tsv
```

# Create a reference package

This section will rely on the submodule `treesapp create` which has been explained in greater detail before [here](https://github.com/hallamlab/TreeSAPP/wiki/Building-reference-packages-with-TreeSAPP).

When building reference packages, it is always best to start with sequences that you can trust. Although at times you may have to settle for sequences that were automatically annotated based on sequence homology based on pairwise alignment, if you can source manually curated sequences -- such as those hosted by SwissProt -- always use those. They can be used 

Fortunately for us, there are plenty of sources for curated PmoA & AmoA sequences. These were downloaded from [TIGRFAM](http://tigrfams.jcvi.org/cgi-bin/index.cgi), [EggNOG v5.0](http://eggnog5.embl.de/#/app/home), and [FunGene](http://fungene.cme.msu.edu/).
For now we'll just use the TIGRFAM seed sequences and EggNOG sequences as these are best curated. Let's call this our seed reference package. There are 72 sequences in these fasta files (confirmed with `grep -c "^>" *faa`).

To speed things along we'll be using FastTree to infer the phylogeny and will skip boostrapping with `--fast --bootstraps 0`.
To remove potential redundant sequences, we'll cluster the candidate reference sequences at 97% similarity using the argument `--similarity/-p`. When clustering the candidate sequences TreeSAPP would normally ask which sequence to use for the representative of the cluster. This can be handy in cases when some sequences are better annotated and/or are especially important. To speed things up even more the flag `--headless` will prevent these requests.

```bash
cat ENOG5028JPK_EggNOGv5.faa TIGR03080.faa >PmoA_AmoA_seed.faa  # Create the input FASTA file
treesapp create \
--fast --bootstraps 0 --headless --overwrite --delete --cluster --trim_align -n 4 -m prot -p 0.97 \
--fastx_input PmoA_AmoA_seed.faa \
-c P_AmoA \
--output P_AmoA_seed
```



# Test the purity of a reference package

```bash
treesapp purity \
--trim_align -m prot -n 4 \
-r Nitrogen_metabolism/Nitrification/P_AmoA/P_AmoA_seed/final_outputs/P_AmoA_build.pkl \
--extra_info ~/Bioinformatics/Hallam_projects/TreeSAPP/dev_utils/TIGRFAM_info.tsv \
-i ~/Bioinformatics/Hallam_projects/TreeSAPP/dev_utils/TIGRFAM_seed_named.faa \
--output Nitrogen_metabolism/Nitrification/P_AmoA/P_AmoA_purity/
```

# Classify new sequences

```bash
treesapp assign \
-n 4 -m prot --trim_align \
--refpkg_dir Nitrogen_metabolism/Nitrification/P_AmoA/P_AmoA_seed/final_outputs/ \
--fastx_input Nitrogen_metabolism/Nitrification/P_AmoA/p_amoA_FunGene9.5_isolates_C65S300_uclust99.faa \
--output Nitrogen_metabolism/Nitrification/P_AmoA/p_amoA_FunGene9.5_isolates_assign/
```

# Analyze the classifications




# Update the reference package with new sequences



```bash
treesapp update \
--fast --bootstraps 0 --headless --overwrite --delete --cluster --trim_align -n 4 -m prot \
--fastx_input Nitrogen_metabolism/Nitrification/P_AmoA/PmoA_AmoA_seed.faa \
--output Nitrogen_metabolism/Nitrification/P_AmoA/P_AmoA_FunGene_update/ \
--skip_assign --treesapp_output Nitrogen_metabolism/Nitrification/P_AmoA/p_amoA_FunGene9.5_isolates_assign/ \
--refpkg_path Nitrogen_metabolism/Nitrification/P_AmoA/P_AmoA_seed/final_outputs/P_AmoA_build.pkl
```


# References

