Good meeting today. I think we discussed a bunch of topics. I've created a digest of the discussion and some of the areas of direction and actionable tasks.

Actionable Tasks:
* Young and Tyler, please create yourselves GitHub accounts (https://github.com). Try to pick usernames that are semi-professional because it has become the de facto way to release code in many instances.
* Young, share the Python code you mentioned related to the BMC publication
- those related to MLTreeMap in Python
- those related to MLTreeBuilder: create_new_func_tree.py, create_trees_utility.py
* I will create new GitHub repos for these
* Young, also send me the original MLTreeMap code because I will also publish that as well. I may have to speak with Christian first
* Young, prepare a demonstration for next Saturday in the Lab

Aims for MLTreeBuilder (v1.0)
* modularize code in Python in the style of MetaPathways such that is can be both stan alone, as well as integrated into existing pipeline
* isolate manual steps in code for convenience
* parallelize RAxML for a local machine
- keep in mind structure for use of super computing grids
* regression test of results to match new Python version with current version of code
- it should produce the exact same output
* regenerate reference trees for publication using the new Python code
* documentation and use cases on GitHub wiki...  possibly publish some example use cases on the GitHub

Aims for MLTreeMap (v2.0) 
Key Aims:
* reimplement in Python separate from tree updater
* protein and nucleotide versions should be merged using auto-detection
* parameter values available in parameter files (e.g., gap-removal or not)
* current visualizations need to at least be accompanied with explanatory output
Optional:
* graphics and visualization through MetaPathways (current visualizations are, however, acceptable)
* want this to develop this so that you can access or interact with the underlying data
* single file of output files from processed RAxML and BLAST results to prevent OS and disk problems
* RAxML calculations on grid with MPI version

Updating Tree of Life with MDM GEBA Tree
* Use TreeBuilder or MLTreeMap (v2.0) to add MDM to Sigarelli Tree of Life
* make the most robust tree possible of life for binning
- merging various lists of markers
* Tree now must be easier to update
* branch length analysis for QC

Updating NCBI Tree
* no more awkin' n' gawkin'
* targeting an oxford bioinformatics application note

Fosmid QC and Single Cell QC
* consulting with Keith on how best to rename full-length fosmids that come from GSC assuming that we have the respective fosmid ends.
* include a length cut-off and a removal of the vector sequences found
* single cell QC to use machine learning methods toapproximate Christoff's work at the JGI
* ultimate goal to isolate target fosmids, virus fosmids, double or tripple targets, and then bone fide contaminants

Readings:
We should familiarize ourself with all the relevant background by reading or rereading the relevant papers. Steven send a quick email to add to the list below in the shared reading folder.

* R. L. Tatusov et al., The COG database: new developments in phylogenetic classification of proteins from complete genomes, Nucleic Acids Research 29, 22–28 (2001).
* M. Stark, S. A. Berger, A. Stamatakis, C. von Mering, MLTreeMap--accurate Maximum Likelihood placement of environmental DNA sequences into taxonomic and functional reference phylogenies, BMC Genomics 11, 461 (2010).
* von Mering C, Hugenholtz P, Raes J, Tringe SG, Doerks T, Jensen LJ, Ward N, Bork P: Quantitative phylogenetic assessment of microbial communities in diverse environments. Science 2007, 315(5815):1126-1130.
* J. Muller et al., eggNOG v2.0: extending the evolutionary genealogy of genes with enhanced non-supervised orthologous groups, species and functional annotations, Nucleic Acids Research 38, D190–5 (2010).
* Rinke et al, Insights into the phylogeny and coding potential of microbial dark matter. Nature (2013) doi:10.1038/nature12352
* Arumugam et al. SmashCommunity: a metagenomic annotation and analysis tool. Oxford Bioinformatics. 2010 Dec 1;26(23):2977-8. doi: 10.1093/bioinformatics/btq536. Epub 2010 Oct 19.
* Harrington et al. SmashCell: a software framework for the analysis of single-cell amplified genome sequences. Bioinformatics. 2010 Dec 1;26(23):2979-80. doi: 10.1093/bioinformatics/btq564. Epub 2010 Oct 21.