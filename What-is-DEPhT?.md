# What is DEPhT?

DEPhT is a new tool for rapid discovery and precise extraction of prophages from bacterial genomes. For prophage discovery, it implements some of the useful components from other prophage identification tools in a more efficient workflow. For precise extraction, it attempts to perform the work that would be done to manually (precisely) extract complete prophage sequences by looking for _attL_/_attR_ at the ends of putative prophages and then trying to map those to an unoccupied _attB_ in a database of reference bacteria.

# Prophage Discovery

Prophage discovery is done by combining three cheap yet powerful discriminators between prophage and bacterial regions of the genome:

1. Average gene size/spacing, in 55-gene windows (prophage regions typically have smaller genes with less intergenic space)
2. Number of strand changes, in 55-gene windows (prophage regions typically exhibit fewer strand changes)
3. Shell or accessory gene discriminator (prophage regions typically carry very few genes present in the bacterial pan-genomic shell)

The first two features are combined in a custom Naïve-Bayes-type classifier which takes less than a second to make predictions on annotated bacterial genomes. The third feature takes just a handful of seconds per genome, taking advantage of the MMseqs2 linclust tool to rapidly cluster all annotated protein-coding genes against genes known to exist as part of either the pan-genomic shell or accessory gene content.

The protein-coding gene content of putative prophage regions discovered using these features may be scanned against HMMs of functionally known phage proteins (runmode dependent). This enables functional annotations of genes in real prophages, while also allowing discrimination against bacterial regions that happen to have architectural features similar to prophages.

The primary advantage of this technique for prophage discovery is that it spends very little time investigating regions unlikely to contain complete prophages. Because of this, DEPhT can predict and annotate complete prophages on a laptop in less time than it takes PHASTER to do the same on a 120-CPU server. Moreover, in the general case, DEPhT extracts these prophages much more precisely _AND_ does not make you wait in a queue before processing your submissions.

# Prophage Extraction

Prophage extraction is done by using BLASTN with a high E-value threshold to identify most nucleotide sequence repeats (length >= 5 bases) near the left and right extremes of predicted prophage regions. Each identified left/right BLASTN pair is scored according to its:

1. bitscore (as a Z-score relative to all other hits)
2. prophage coverage (as a distance between left/right pairs)
3. proximity to a predicted integrase

Finally, each scored pair gets a bonus if it appears to correspond with an _attB_ in a related bacterium (BLASTN search against reference genomes).

Our scoring algorithm appears to yield very good results in _Mycobacterium_ prophages - in the average case prophage predictions are accurate to within a few bases of the correct _attL_/_attR_.

# Disclaimer

While we expect that training models on hosts other than _Mycobacterium_ would enable comparable output quality, as yet we have no data to support any claims that DEPhT would work equally well in other bacteria. 