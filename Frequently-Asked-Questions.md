### Why is TreeSAPP reporting an error where an argument is unrecognized?

This could be due to several reasons. The most common is a spelling mistake in the argument name, like `--fasta_input` instead of the correct `--fastx_input`.

If the argument names all look correct you should check the position of backslashes at the end of lines if you are inputting a multi-line command. There must be a space between a previous argument and a backslash for the command to be interpreted correctly. For example, the following would fail with TreeSAPP complaining ‘output_directory’ is not recognized:
```
treesapp assign \
-i sample.fasta\
-o output_directory
```

### Do I need to run commands like `treesapp assign` and `treesapp abundance` for each reference package separately?

Generally no, all the reference packages should be processed together. This can be accomplished by copying all the reference packages you’re analyzing in a single directory and pointing the treesapp assign and any other commands to it with the --refpkg_dir option. Note that commands that have the argument --refpkg_path, such as treesapp update and treesapp colour, DO need to be ran separately for each reference package.

### Why is TreeSAPP saying file already exists?

This error crops up when the output directory already exists from a previous run.
You should include the `--overwrite` flag in your TreeSAPP command and try again.

### What do I need to know about the error “Clade exclusion analysis could not be performed for training the reference package models” from `treesapp create`?

This error can arise when the reference package being created is very small or if the reference sequences lack species-level taxonomic labels. The reference package .pkl file can normally be used but `treesapp assign` will be more prone to over-classification where the assigned taxonomic labels may be too resolved (closer to species) than they should be for their evolutionary distance.

### Is it okay if `treesapp purity` fails because no alignments were found?

Yes, this is fine. The TIGRFAM seed reference database used is small and not comprehensive. Therefore, it is entirely expected that reference packages for many protein families will not be able to recruit alignments. Still, this result also indicates that the reference package doesn’t contain misclassified sequences related to orthologs in the database, which is comforting to know.

### What do the abundance values in the iTOL figures represent? Are they pulled from the "Abundance" column in the classification table or derived from other values?

The rendered abundance values mapping to each leaf in the iTOL phylogeny come from the abundance column in the classification table.
The abundances in the table are set to 1.0 for each classified protein if FASTQs weren't provided (indicating an observation), and are otherwise TPM or FPKM (depending on the options provided) if FASTQs were provided to `treesapp assign` or `treesapp abundance`.

The values displayed in the iTOL histogram are the cumulative values for each leaf in the tree.
These are cumulative values because the abundance values of sequences that map to an internal edge in the tree (i.e. not a leaf) are evenly divided among descendant leaves.
