# General
The case report uses a variety of data files that represent the reference genome. The package comes with files for hg19 and hg38.

The data files include:
 - gencode: GENCODE gene models in GTF/GFF3 formats. This could be downloaded from the GENCODE genome. The [hg19](https://www.gencodegenes.org/human/release_19.html) could be downloaded by running: `wget http://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_19/gencode.v19.annotation.gtf.gz`
 - genes: similar to gencode, but with single entry per gene representing the entire range of the gene. An example file: [gencode.v19.genes.gtf](http://mskilab.com/fishHook/hg19/gencode.v19.genes.gtf).
 - chrom_sizes: table with two columns (no header) with the name of each chromosome and the length of the chromosome
 - cytoband: tabular file describing the genomic locations of cytobands. An example file: [hg19.cytoband.txt](../blob/master/data/hg19/hg19.cytoband.txt).

# Specifying the reference genome files
In order to specify the reference genome files you can use the `--ref_files`. You can either choose the files that are provided with the package for hg19 or hg38 by specifying `--ref-files hg19` or `--ref-files hg38` or provide a tabular file that specifies the path to each of the reference genome files. The paths provided in the table could be either absolute files, or relative files, where the relative path is relative to the library directory (namely, the clone of the github repository). For the `gencode` and `genes` a URL could also be supplied.