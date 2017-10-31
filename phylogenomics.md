# A look at our bins in a phylogenetic context. 
### 1. We saved our collection and generated a "SUMMARY_default" directory in our anvio directory.  We want to pull out each of the fasta files that we created during the binning exercise.
  
    mkdir phylogenomics 
    cp SUMMARY_default/bin_by_bin/Bin_*/*.fa phylogenomics/
    cd phylogenomics
    for i in *.fa; do anvi-script-FASTA-to-contigs-db $i; done

"anvi-script-FASTA-to-contigs-db is a very simple script that runs anvi-script-reformat-fasta (to make sure deflines are clean), anvi-gen-contigs-database to create a contigs database for the FASTA file, and anvi-run-hmms to run default HMM profiles on the resulting contigs database. You can do all these steps manually to have more control over the process."