# A look at our bins in a phylogenetic context. another [example](http://merenlab.org/2017/06/07/phylogenomics/) of a similar exercise with more description. 
### 1. We saved our collection and generated a "SUMMARY_default" directory in our anvio directory.  We want to pull out each of the fasta files that we created during the binning exercise and create a contigs.db for each
  
    mkdir phylogenomics 
    cp SUMMARY_default/bin_by_bin/Bin_*/*.fa phylogenomics/
    cd phylogenomics
    for i in *.fa; do anvi-script-FASTA-to-contigs-db $i; done

"anvi-script-FASTA-to-contigs-db is a very simple script that runs anvi-script-reformat-fasta (to make sure deflines are clean), anvi-gen-contigs-database to create a contigs database for the FASTA file, and anvi-run-hmms to run default HMM profiles on the resulting contigs database. You can do all these steps manually to have more control over the process."

###2.  Make a genomes file..use emacs, text editor, or excel.  It must look like this.

    Bin_1-contigs	Bin_1-contigs.db
    Bin_10-contigs	Bin_10-contigs.db
    Bin_11-contigs	Bin_11-contigs.db
    Bin_2-contigs	Bin_2-contigs.db
    Bin_3-contigs	Bin_3-contigs.db
    Bin_4-contigs	Bin_4-contigs.db
    Bin_6-contigs	Bin_6-contigs.db
    Bin_7-contigs	Bin_7-contigs.db
    Bin_9-contigs	Bin_9-contigs.db