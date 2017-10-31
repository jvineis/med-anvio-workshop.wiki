# A look at our bins in a phylogenetic context. another [example](http://merenlab.org/2017/06/07/phylogenomics/) of a similar exercise with more description.  [ETE toolkit](https://github.com/etetoolkit/ete) is also pretty cool 

### 1. We saved our collection and generated a "SUMMARY_default" directory in our anvio directory.  We want to pull out each of the fasta files that we created during the binning exercise and create a contigs.db for each
  
    mkdir phylogenomics 
    cp SUMMARY_default/bin_by_bin/Bin_*/*.fa phylogenomics/
    cd phylogenomics
    ls Bin* | cut -f 1 -d "-" | sort | uniq > genomes.txt
    for i in `cat genomes.txt`; do mv $i'-contigs.fa' $i'_contigs.fa'; done
   
    for i in *.fa; do anvi-script-FASTA-to-contigs-db $i; done

"anvi-script-FASTA-to-contigs-db is a very simple script that runs anvi-script-reformat-fasta (to make sure deflines are clean), anvi-gen-contigs-database to create a contigs database for the FASTA file, and anvi-run-hmms to run default HMM profiles on the resulting contigs database. You can do all these steps manually to have more control over the process."

### 2.  Make a genomes file..use emacs, text editor, or excel.  It must look like this.  Save it as "external-genomes.txt"
We should also look at our summary output while the anvi-script-FASTA-to-contigs-db is running. 
    
    name    contigs_db_path
    Bin_1_contigs	Bin_1_contigs.db
    Bin_10_contigs	Bin_10_contigs.db
    Bin_11_contigs	Bin_11_contigs.db
    Bin_2_contigs	Bin_2_contigs.db
    Bin_3_contigs	Bin_3_contigs.db
    Bin_4_contigs	Bin_4_contigs.db
    Bin_6_contigs	Bin_6_contigs.db
    Bin_7_contigs	Bin_7_contigs.db
    Bin_9_contigs	Bin_9_contigs.db

### 3. When the each of the databases are complete.  we can look into the available genes to align for phylogenetic inference.

    anvi-get-sequences-for-hmm-hits --external-genomes external-genomes.txt \
                                   --list-hmm-sources

    anvi-get-sequences-for-hmm-hits --external-genomes external-genomes.txt \
                                   --hmm-source Campbell_et_al \
                                   --list-available-gene-names

### 4. Produce a concatenated set of sequences for phylogenetic analysis.  

    anvi-get-sequences-for-hmm-hits --external-genomes external-genomes.txt \
                                -o concatenated-proteins.fa \
                                --hmm-source Campbell_et_al \
                                --gene-names Ribosomal_L1,Ribosomal_L2,Ribosomal_L3,Ribosomal_L4,Ribosomal_L5,Ribosomal_L6 \
                                --return-best-hit \
                                --get-aa-sequences \
                                --max-num-genes-missing-from-bin 0 \
                                --concatenate

### 5.  Generate a tree file -  YOU MIGHT WANT TO CONSIDER THAT THERE ARE MANY OTHER TREE BUILDING APPROACHES. 

    anvi-gen-phylogenomic-tree -f concatenated-proteins.fa \
                           -o phylogenomic-tree.txt

### 6. Open your beautiful tree.. "Don't worry if it doesn't look like the other trees, each tree is special and so are you" - Bob Ross

    anvi-interactive -p phylogenomic-profile.db \
                 -t phylogenomic-tree.txt \
                 --title "Bob Ross Tree" \
                 --manual

### 6.  We could have done this more simply but I wanted to show you how it was done with outside sources such as NCBI genomes.  Here is how I would normally do this with MAGs that I created.

    anvi-get-sequences-for-hmm-hits -c p214_contigs.db \
                                     -p PROFILE.db \
                                     -o concatenated-proteins.fa \
                                     --hmm-source Campbell_et_al \
                                     --gene-name Ribosomal_L1,Ribosomal_L2,Ribosomal_L3,Ribosomal_L4,Ribosomal_L5,Ribosomal_L6 \
                                     --return-best-hit \
                                     --get-aa-sequences \
                                     --max-num-genes-missing-from-bin 2 \
                                     --concatenate


    
    



