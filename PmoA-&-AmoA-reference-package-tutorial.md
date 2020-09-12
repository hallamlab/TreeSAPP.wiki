# Introduction

In this tutorial we will cover most of the available modules in TreeSAPP<sup>[1](#references)</sup>:
 `create`, `package`, `purity`, `assign`, `update`, and `layer`.

The protein family we'll be focusing on is that of the copper-containing membrane-bound monooxygenases<sup>[2](#references)</sup>. This family contains particulate methane monooxygenase (pMMO) and ammonia monooxygenase (AMO) and we'll be building a reference package for the alpha subunits of these enzymes called XmoA.

**Supported version(s) ==0.8.7** or the accompanying singularity container.

***

# Table of Contents

- [Prerequisites](#Prerequisites)
- [Create a reference package](#create-a-reference-package)
- [Test the purity of a reference package](#test-the-purity-of-a-reference-package)
- [Classify new sequences](#classify-new-sequences)
- [Analyze the classifications](#analyze-the-classifications)
  * [iTOL](#iTOL)
  * [Classification table](#classification-table)
- [Update the reference package with new sequences](#update-the-reference-package-with-new-sequences)
- [Annotate clades](#annotate-clades)
  * [Manual annotation in iTOL](#manual-annotation-in-iTOL)
  * [Reclassify and layer annotations onto classification table](#reclassify-and-layer-annotations-onto-classification-table)
- [Final words](#final-words)
- [References](#references)


# Prerequisites

The tutorial relies on a `singularity` container with a specific version of TreeSAPP installed (0.8.7). Instructions on how to install `singularity` are available on their website at [sylabs.io](https://sylabs.io/guides/3.5/user-guide/quick_start.html#quick-installation-steps). We will be using the Singularity Image Format (SIF) file available at: https://cloud.sylabs.io/library/cmorganl/default/treesapp.

Running the tutorial will require approximately 1 Gb of disk space.

To get started, create a directory to work in and move into it.
```bash
mkdir ts_tutorial; cd ts_tutorial/
```

Pull the singularity file (if you haven't already) then copy it to this directory and check its version.

```bash
singularity pull --arch amd64 library://cmorganl/default/treesapp:dev-0.8.7
mv treesapp_dev-0.8.7.sif treesapp.sif
singularity exec treesapp.sif treesapp info
```

Next, download the fasta files we'll be using to create and update our XmoA reference package.

```bash
wget https://raw.githubusercontent.com/hallamlab/RefPkgs/master/Nitrogen_metabolism/Nitrification/XmoA/TIGR03080.faa
wget https://raw.githubusercontent.com/hallamlab/RefPkgs/master/Nitrogen_metabolism/Nitrification/XmoA/ENOG5028JPK_EggNOGv5.faa
wget https://raw.githubusercontent.com/hallamlab/RefPkgs/master/Nitrogen_metabolism/Nitrification/XmoA/p_amoA_FunGene9.5_isolates_C65S300_uclust99.faa
wget https://raw.githubusercontent.com/hallamlab/RefPkgs/master/Nitrogen_metabolism/Nitrification/XmoA/uniprot-AmoA.fasta
wget https://raw.githubusercontent.com/hallamlab/RefPkgs/master/Nitrogen_metabolism/Nitrification/XmoA/uniprot-EmoA.fasta
wget https://raw.githubusercontent.com/hallamlab/RefPkgs/master/Nitrogen_metabolism/Nitrification/XmoA/uniprot-PxmA.fasta
```

There are some additional files that we'll use to evaluate the quality of the final reference package as well.
Download these from the TreeSAPP repository.

```bash
wget https://raw.githubusercontent.com/hallamlab/TreeSAPP/master/dev_utils/TIGRFAM_seed_named.faa
wget https://raw.githubusercontent.com/hallamlab/TreeSAPP/master/dev_utils/TIGRFAM_info.tsv
```

# Create a reference package

This section will rely on the submodule `treesapp create` which has been explained in greater detail [here](https://github.com/hallamlab/TreeSAPP/wiki/Building-reference-packages-with-TreeSAPP).

When building reference packages, it is always best to start with sequences that you can trust. Although at times you may have to settle for sequences that were automatically annotated based on sequence homology inferred by pairwise alignment, if you can source manually curated sequences -- such as those hosted by SwissProt -- always use those.

Fortunately for us, there are plenty of sources for curated PmoA & AmoA sequences. These were downloaded from [TIGRFAM](http://tigrfams.jcvi.org/cgi-bin/index.cgi), [EggNOG v5.0](http://eggnog5.embl.de/#/app/home), and [FunGene](http://fungene.cme.msu.edu/).
For now we'll just use the TIGRFAM seed sequences and EggNOG sequences as these are best curated. Let's call this our seed reference package. There are 72 sequences in these fasta files (confirmed with `grep -c "^>" *faa`).

To speed things along we'll be using FastTree to infer the phylogeny and will skip bootstrapping with `--fast --bootstraps 0`.
To remove potential redundant sequences, we'll cluster the candidate reference sequences at 97% similarity using the argument `--similarity/-p`. When clustering the candidate sequences TreeSAPP would normally ask which sequence to use for the representative of the cluster. This can be handy in cases when some sequences are better annotated and/or are especially important. To speed things up even more the flag `--headless` will prevent these requests. This command will take ~2 minutes to complete.

```bash
cat ENOG5028JPK_EggNOGv5.faa TIGR03080.faa >XmoA_seed.faa  # Create the input FASTA file
singularity exec treesapp.sif treesapp create \
--fast --bootstraps 0 --headless --overwrite --delete --cluster --trim_align -n 4 -m prot -p 0.97 \
--fastx_input XmoA_seed.faa \
-c XmoA \
--output XmoA_seed
```

The final reference package file is located in ./XmoA_seed/final_outputs/XmoA_build.pkl. This file contains all the individual components of a reference package (multiple sequence alignment, profile HMM, phylogenetic tree, taxonomic lineages) as well as some other data. These files were bundled up using the [joblib](https://joblib.readthedocs.io/en/latest/persistence.html) Python library. They can be accessed individually using the submodule `treesapp package`.

You'll notice that you're prompted to edit the 'refpkg_code' attribute of the reference package once `treesapp create` finished:

```
To integrate this package for use in TreeSAPP the following steps must be performed:
1. Replace the current refpkg_code 'Z1111' with:
`treesapp package edit refpkg_code $code --overwrite --refpkg_path XmoA_seed/final_outputs/XmoA_build.pkl` where $code is a unique identifier.
2. Copy XmoA_seed/final_outputs/XmoA_build.pkl to a directory containing other reference packages you want to analyse. This may be in treesapp_venv/lib/python3.7/site-packages/treesapp//data/ or elsewhere
```

This code must be unique across all the reference packages you're using and follow the same format: first character is alphabetical, followed by four numbers. It's assigned the temporary string 'Z1111' but should be changed if you're using multiple reference packages. Let's change it to 'N0102' with:

```bash
singularity exec treesapp.sif treesapp package edit refpkg_code N0102 --overwrite --refpkg_path XmoA_seed/final_outputs/XmoA_build.pkl
```

If you plan on just using this one reference package then you don't *really* need to worry about changing it.

We can also modify the reference package's description while we're here.

```bash
singularity exec treesapp.sif treesapp package edit description "Alpha subunits of copper membrane monooxygenase enzymes" --overwrite --refpkg_path XmoA_seed/final_outputs/XmoA_build.pkl
```

# Test the purity of a reference package

Next we're going to determine whether there were any mis-annotated sequences that were included in our reference package with `treesapp purity`.

To do this, we take a well-curated database and attempt to classify sequences in it using `treesapp assign`. The results are then analysed and displayed for the user to evaluate. If there are any unexpected classifications this may indicate the presence of mis-annotated sequences in your reference package or there are popular domains in the reference package's sequences that are causing it to classify false positives. If you encounter this, you have a few options at your disposal.  
First, you could manually identify and remove the contamination then rebuild the reference package. Second, you could rebuild the reference package using a profile HMM to filter sequences and only build the reference package from homologous sequences. Third, you could retain all sequences and annotate all clades in the tree with their protein family, gene name, activity, etc. and use `treesapp layer` to sort these out after classifying query sequences with `treesapp assign`. More on this later.

The TIGRFAM database is fairly comprehensive, representing 4488 different groups in version 15, and by using just the seed sequences we can be fairly sure we won't be evaluating our classifications with mis-annotated sequences.

```bash
singularity exec treesapp.sif treesapp purity \
--trim_align -m prot -n 4 \
-r XmoA_seed/final_outputs/XmoA_build.pkl \
--extra_info TIGRFAM_info.tsv \
-i TIGRFAM_seed_named.faa \
--output XmoA_purity/
```

The important bit of the output should look like this:
```
Summarizing assignments for reference package XmoA
Ortholog	Hits	Leaves	Tree-coverage	Description
--------------------------------------------------------------------------------
TIGR03080	3	3	7.3	methane monooxygenase/ammonia monooxygenase, subunit A
```

From this summary it appears that the reference package classified three homologous sequences that were placed at leaf nodes in the tree (i.e. they're closely related) and the sequences were all from the family TIGR03080, also known as 'methane monooxygenase/ammonia monooxygenase, subunit A'. In all, we're probably good to proceed!

# Classify new sequences

At this point you're able to use this reference package to classify sequences in any dataset. For this tutorial though, we're going to classify PmoA and AmoA sequences sourced from FunGene. The sequences are from genomes of isolates and, because of FunGene's quality annotation pipeline, can likely be trusted.

The command `treesapp assign` is perhaps the most popular command and is described in detail [elsewhere](https://github.com/hallamlab/TreeSAPP/wiki/Classifying-sequences-with-treesapp-assign).  
For this command, we will use BMGE to trim the multiple sequence alignments prior to phylogenetic placement with the `--trim_align` flag.
To use the PmoA and AmoA reference package we've built instead of any other reference packages that come with TreeSAPP we can use the argument `--refpkg_dir` with the path to a directory containing reference packages we want to use.

```bash
singularity exec treesapp.sif treesapp assign \
-n 4 -m prot --trim_align \
--refpkg_dir XmoA_seed/final_outputs/ \
--fastx_input p_amoA_FunGene9.5_isolates_C65S300_uclust99.faa \
--output p_amoA_FunGene9.5_isolates_assign/
```

The command should take a few seconds to run and if you see a 'TreeSAPP has finished successfully.' then you're good to move on.

# Analyze the classifications

## iTOL

First off, we can quickly and easily view where the sequences were placed on the phylogeny using the interactive Tree of Life (iTOL)<sup>[3](#references)</sup>.
Navigate to https://itol.embl.de/ using a web browser. Open the directory `p_amoA_FunGene9.5_isolates_assign/iTOL_output/XmoA/` and upload the file XmoA_complete_profile.jplace. This JPlace file contains both the phylogeny and the location of the placements that will be visualized.  
Next, navigate to the page displaying the phylogeny and click-and-drag the file `XmoA_labels.txt` into the iTOL window. This should convert the TreeSAPP identifiers (e.g. 1_XmoA) to more useful descriptions with the organism name and accession for each leaf node.  

Finally, turn on the "Phylogenetic Placements" dataset (right of the screen) and the figure should look identical to this figure on the right.

<p>
    <img align="right" src="https://github.com/hallamlab/TreeSAPP/blob/master/docs/P_AmoA_tutorial_iTOL.png" width="600px">
</p>

The XmoA phylogeny with FunGene sequences placed onto it. 
The red bubbles represent sequence placements with the size of the bubble indicating the number of placements on a branch.
There were 74 sequences classified, 34 of which were placed on the clade representing members of the _Gammaproteobacteria_ order _Methylococcales_. Another 15 sequences were placed on the clade of _Betaproteobacteria_, represented by the genera _Nitrosospira_ and _Nitrosomonas_.  


## Classification table

The classification table contains detailed information corresponding to each classified query sequence.
It is a tab-delimited table that can be read by a variety of tools. I tend to do all of my downstream analyses in R and in this case it is trivial to import and begin visualizing different components of the classifications, and it would be similarly easy to use Python with its rich suite of data visualization libraries too.

Here are the first few lines from `p_amoA_FunGene9.5_isolates_assign/final_outputs/marker_contig_map.tsv`:
```
Sample	Query	Marker	Length	Taxonomy	Confident_Taxonomy	Abundance	iNode	LWR	EvoDist	Distances
p_amoA_FunGene9.5_isolates_C65S300_uclust99	ABB69919  coded_by=<1..>626,organism=Nitrosospira sp. GS832,definition=ammonia monooxygenase subunit A	XmoA	189	r__Root; d__Bacteria; p__Proteobacteria; c__Betaproteobacteria; o__Nitrosomonadales; f__Nitrosomonadaceae; g__Nitrosospira; s__Nitrosospira briensis	r__Root; d__Bacteria; p__Proteobacteria; c__Betaproteobacteria; o__Nitrosomonadales; f__Nitrosomonadaceae; g__Nitrosospira; s__Nitrosospira briensis	1.0	2	1.0	0.006	0.0,0.006,0.0
p_amoA_FunGene9.5_isolates_C65S300_uclust99	ABB69922  coded_by=<1..>626,organism=Nitrosospira sp. NIJS16,definition=ammonia monooxygenase subunit A	XmoA	189	r__Root; d__Bacteria; p__Proteobacteria; c__Betaproteobacteria; o__Nitrosomonadales; f__Nitrosomonadaceae; g__Nitrosospira; s__Nitrosospira multiformis	r__Root; d__Bacteria; p__Proteobacteria; c__Betaproteobacteria; o__Nitrosomonadales; f__Nitrosomonadaceae; g__Nitrosospira; s__Nitrosospira multiformis	1.0	3	1.0	0.03	0.012,0.018,0.0
p_amoA_FunGene9.5_isolates_C65S300_uclust99	ABM54175  coded_by=<1..>725,organism=Nitrosospira sp. Wyke8,definition=AmoA	XmoA	234	r__Root; d__Bacteria; p__Proteobacteria; c__Betaproteobacteria; o__Nitrosomonadales; f__Nitrosomonadaceae; g__Nitrosospira	r__Root; d__Bacteria; p__Proteobacteria; c__Betaproteobacteria; o__Nitrosomonadales; f__Nitrosomonadaceae; g__Nitrosospira	1.0	5	0.3498758655	0.044	0.006,0.006,0.032
```

Here are the fields and a brief description of each:
* **Sample** is the prefix of the FASTA file storing query sequences, except when the `--fpkm` flag is used in which case the name is taken from the FASTQ file(s). This ensures the rows are unique in case multiple classification tables are concatenated. Note: the intervening headers would need to be removed, potentially with `grep -v "^Sample"`.
* **Query** is the name of the classified query sequence (e.g. contig or ORF name).
* **Marker**: Name of the reference package (i.e. gene or protein name) the query sequence was classified as. If you are unfamiliar with this name, `treesapp info -v` or `treesapp package view description` with the path to the reference package can give you a brief description.
* **Length**: Length of the query sequence that was aligned to the reference profile HMM and subsequently used for phylogenetic placement. This could be, and usually is, a subsequence of the full-length ORF or protein sequence.
* **Taxonomy**: Taxonomic label assigned to the query sequence based on LCA alone. Should only be used for development and testing purposes.
* **Confident_Taxonomy**: Final taxonomic label assigned to the query sequence.
* **Abundance**: The abundance of the query sequence in the dataset. If `--fpkm` was not used it is set to 1, otherwise it is a fragments per kilobase per million mappable reads (FPKM) value.
* **iNode**: The internal node number representing where on the reference phylogeny the query sequence was placed.
* **LWR**: Likelihood weight ratio assigned to the query by RAxML-EPA.
* **EvoDist**: Sum of all phylogenetic distances calculated by RAxML-EPA as well as the average node-to-tip distances.
* **Distances**: A comma-separated list of the distances that summed to equal `EvoDist`

# Update the reference package with new sequences

The XmoA_seed reference package was pretty small with just 41 sequences (information was retrieved using `treesapp package view num_seqs -r XmoA_seed/final_outputs/XmoA_build.pkl`). Also, there were only bacterial sequences included in this version and we know there are archaeal ammonia oxidizers too! Let's see if we can expand on this seed reference package using the sequences from FunGene.

You have already seen many of these flags and arguments before and they're used again here just to remind TreeSAPP that we want results fast. A couple of new ones are used though.  
`treesapp update` relies on the outputs produced by `treesapp assign`, it won't take just any old FASTA file. So we'll guide it to the relevant output directory with `--treesapp_output p_amoA_FunGene9.5_isolates_assign/`. From there it will figure out what sequences were classified and what their assigned lineages were.  
By default TreeSAPP will use the lineage that was assigned to each classified query sequence from the `treesapp assign` outputs. Since these sequences are from FunGene (and originally GenBank) they have NCBI accessions, meaning we can use that information to download their true taxonomic lineages. To activate that we use the `--skip_assign` flag.  
Lastly, we must give it the path to the reference package to update with `--refpkg_path XmoA_seed/final_outputs/XmoA_build.pkl`.

```bash
singularity exec treesapp.sif treesapp update \
--fast --bootstraps 0 --headless --overwrite --delete --cluster --trim_align -n 4 -m prot \
--fastx_input XmoA_seed.faa \
--output XmoA_FunGene_update/ \
--skip_assign --treesapp_output p_amoA_FunGene9.5_isolates_assign/ \
--refpkg_path XmoA_seed/final_outputs/XmoA_build.pkl
```

Alright, it looks like 45 new sequences were introduced to the reference package, bringing the total to 86 sequences and more than doubling it's previous size! And judging from the taxonomic rank summary printed during runtime both Archaea and Bacteria are now included.

# Annotate clades

Protein families vary in their evolutionary complexity; many, especially genes involved in scavenging and metabolising nutrients, have often been involved in some gene duplication and/or lateral gene transfer event while others have remained sessile within their host. Moreover, even highly related enzymes in a phylogeny do vary in their activities and it is often valuable to annotate such features.

This section is also described in this [short tutorial](https://github.com/hallamlab/TreeSAPP/wiki/Layering-annotations-onto-classifications).

## Manual annotation in iTOL

The first step towards annotating functional features for individual reference packages is making a mapping file between tree nodes and functional information. This can be accomplished using iTOL's interface.

For this you will need two web browser windows open: one for the phylogeny with TreeSAPP IDs, and the other for the phylogeny with taxonomy and accession IDs for each leaf node (made by dragging `XmoA_labels.txt` into the iTOL window like before). If you are familiar with the phylogeny's topology and/or the sequences in the reference package you can begin colouring the clades.

If you are not familiar with the evolution of a protein family it may be helpful to find reference sequences for the activity, function, or other feature you're interested in and place them on the tree with `treesapp assign`. Then, guided by these sequences, it should be easier to colour the clades. As an example, let's place some sequences of ammonia-oxidizing Bacteria (AOB) on the phylogeny.

```bash
singularity exec treesapp.sif treesapp assign \
-n 4 -m prot --trim_align \
--refpkg_dir XmoA_FunGene_update/final_outputs/ \
--fastx_input uniprot-AmoA.fasta \
--output AmoA_assign/
```

You can visualize these placements in iTOL as we have done before.

To colour the clades begin by clicking on a node and under the "Editing" section of the node popup menu, hover over "Color" and select "New color range". Fill in the colour range label, select a colour to represent the clade and click "Create new color range". Repeat for all clades to be annotated then save all changes.  
When all of the clades have been annotated you can then export the coloured ranges file. Navigate to the "Export" page of the "Controls" toolbar in the top right corner of the viewer. Change the format to "Colors and styles annotation" then click "Export" and download the file to the tutorial directory, changing the default name to "XmoA_Function_colors.txt".  
More information is available on iTOL's [help pages](https://itol.embl.de/help.cgi#ranges).

Perhaps when you're done annotating enough clades your phylogeny will look something like this:


<p align="center">
<img src="https://github.com/hallamlab/TreeSAPP/blob/ng-update/docs/XmoA_tutorial_iTOL_colours.png" width="800px">
</p>


## Reclassify and layer annotations onto classification table

First, let's reclassify the isolate sequences from FunGene.

```bash
singularity exec treesapp.sif treesapp assign \
-n 4 -m prot --trim_align \
--refpkg_dir XmoA_FunGene_update/final_outputs/ \
--fastx_input p_amoA_FunGene9.5_isolates_C65S300_uclust99.faa \
--output p_amoA_FunGene9.5_isolates_update_assign/
```

With the clade colours file in the tutorial directory, it is now simple to assign each of the classified query sequences to its respective functional guild with `treesapp layer`.

```bash
singularity exec treesapp.sif treesapp layer \
--colours_style XmoA_function.txt \
--refpkg_dir XmoA_FunGene_update/final_outputs/ \
--treesapp_output p_amoA_FunGene9.5_isolates_update_assign/
```

The output of this command is `p_amoA_FunGene9.5_isolates_update_assign/final_outputs/extra_annotated_marker_contig_map.tsv`. It is identical to the original marker_contig_map.tsv file, but contains an extra column for the functional annotations:

```
Sample	Query	Marker	Length	Taxonomy	Confident_Taxonomy	Abundance	iNode	LWR	EvoDist	Distances	function
p_amoA_FunGene9.5_isolates_C65S300_uclust99	BAH22830  coded_by=1142..1954,organism=Methylococcaceae bacterium ET-SHO,definition=methane monooxygenase protein A1	XmoA	241	r__Root; d__Bacteria; p__Proteobacteria; c__Gammaproteobacteria; o__Methylococcales; f__Methylococcaceae	r__Root; d__Bacteria; p__Proteobacteria; c__Gammaproteobacteria; o__Methylococcales; f__Methylococcaceae	1.0	25	1.00.0	0.0,0.0,0.0	EmoA
p_amoA_FunGene9.5_isolates_C65S300_uclust99	AAB53437  coded_by=1289..2113,organism=Nitrosospira sp. NpAV,definition=ammonia monooxygenase 3 subunit A	XmoA	242	r__Root; d__Bacteria; p__Proteobacteria; c__Betaproteobacteria; o__Nitrosomonadales; f__Nitrosomonadaceae; g__Nitrosospira; s__Nitrosospira lacus	r__Root; d__Bacteria; p__Proteobacteria; c__Betaproteobacteria; o__Nitrosomonadales; f__Nitrosomonadaceae; g__Nitrosospira; s__Nitrosospira lacus	1.0	33	1.0	0.01	0.01,0.0,0.0	PxmA
p_amoA_FunGene9.5_isolates_C65S300_uclust99	AAB38709  coded_by=36..860,organism=Nitrosospira briensis,definition=ammonia-monooxygenase subunit A	XmoA	242	r__Root; d__Bacteria; p__Proteobacteria; c__Betaproteobacteria; o__Nitrosomonadales; f__Nitrosomonadaceae; g__Nitrosospira; s__Nitrosospira briensis	r__Root; d__Bacteria; p__Proteobacteria; c__Betaproteobacteria; o__Nitrosomonadales; f__Nitrosomonadaceae; g__Nitrosospira; s__Nitrosospira briensis	1.0	34	1.0	0.01	0.002,0.008,0.0	PxmA
p_amoA_FunGene9.5_isolates_C65S300_uclust99	ABM54175  coded_by=<1..>725,organism=Nitrosospira sp. Wyke8,definition=AmoA	XmoA	234	r__Root; d__Bacteria; p__Proteobacteria; c__Betaproteobacteria; o__Nitrosomonadales; f__Nitrosomonadaceae; g__Nitrosospira; s__Nitrosospira sp. Wyke8	r__Root; d__Bacteria; p__Proteobacteria; c__Betaproteobacteria; o__Nitrosomonadales; f__Nitrosomonadaceae; g__Nitrosospira; s__Nitrosospira sp. Wyke8	1.0	44	0.977263625	0.0	0.0,0.0,0.0	PxmA
```

# Final words

- There is an important clade missing from the XmoA reference package: The ammonia-oxidizing Archaea (AOA)<sup>[4](#references)</sup>.  
These are present in the FunGene sequences but were not classified by the initial `treesapp assign` command because they are too different from the reference sequences in the seed. Repeating `treesapp assign` and `treesapp update` with the updated reference package would include them.
- If you plan on creating new reference packages please consider contributing to our [reference package repository](https://github.com/hallamlab/RefPkgs).

# References

1. Morgan-Lang, C., McLaughlin, R., Armstrong, Z., Zhang, G., Chan, K., & Hallam, S. J. (2020). TreeSAPP: The Tree-based Sensitive and Accurate Phylogenetic Profiler. Bioinformatics, 1–8. https://doi.org/10.1093/bioinformatics/btaa588
2. Khadka, R., Clothier, L., Wang, L., Lim, C. K., Klotz, M. G., & Dunfield, P. F. (2018). Evolutionary History of Copper Membrane Monooxygenases. Frontiers in Microbiology, 9(October), 1–13. https://doi.org/10.3389/fmicb.2018.02493
3. Letunic, I., & Bork, P. (2019). Interactive Tree Of Life (iTOL) v4: recent updates and new developments. Nucleic Acids Research, 47(W1), W256–W259. https://doi.org/10.1093/nar/gkz239
4. Alves, R. J. E., Minh, B. Q., Urich, T., von Haeseler, A., & Schleper, C. (2018). Unifying the global phylogeny and environmental distribution of ammonia-oxidising archaea based on amoA genes. Nature Communications, 9(1), 1517. https://doi.org/10.1038/s41467-018-03861-1
