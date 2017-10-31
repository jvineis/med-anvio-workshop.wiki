# Here we use the merged and filtered illumina 16s rRNA genes as input to MED and visualize the resulting amplicon sequence variants (ASV)s using phyloseq and maybe Gephi too.  

## 1.  Merge all of the sequences together

    cat *MERGED-MAX-MISMATCH-3 > sequences-to-oligotype.fa

    o-pad-with-gaps sequences-to-oligotype.fa -o sequences-to-oligotype-padded.fa

## 2.  Run MED

    decompose sequences-to-oligotype-padded.fa -M 20  

## 3.  Explore the output!
## 4.  Here is a way to assign taxonomy using [vsearch](https://github.com/torognes/vsearch).  The NODE-REPRESENTATIVES.fa is a file produced by the decompose command.  First we need to remove the "-" characters from this file. 

    cd sequences-to-oligotype-padded-m0.10-A0-M20-d4
    sed 's/-//g' NODE-REPRESENTATIVES.fasta > NODE-REPRESENTATIVES--.fa
    mv NODE-REPRESENTATIVES--.fa NODE-REPRESENTATIVES.fa
    grep ">" NODE-REPRESENTATIVES.fasta | cut -f 1 -d "|" | sed 's/>//g' > NODE-IDs.txt

## 5.  Then we search our sequences against the silva tax table.  First we need to download the silva taxonomy table and taxonomy ids from the dropbox and put it somewhere that you will remember.  Mine lives here "/Users/joevineis/scripts/databas/"

    vsearch --usearch_global NODE-REPRESENTATIVES.fa --db /Users/joevineis/scripts/databas/silva119.fa --blast6out NODE-HITS.txt --id 0.6

####  perform some file formatting steps.
    
    cut -f 1 -d "|" NODE-HITS.txt > NODE-HITS-1.txt
    cut -f 2 NODE-HITS.txt > NODE-HITS-2.txt
    paste NODE-HITS-1.txt NODE-HITS-2.txt > NODE-HITS-1-2.txt
    rm NODE-HITS-1.txt
    rm NODE-HITS-2.txt
    mv NODE-HITS-1-2.txt NODE-HITS.txt
    

## 6. Now we can make a phyloseq taxa object using this [script](https://github.com/jvineis/med-anvio-workshop/blob/master/mu-silva_ids_to_phyloseq.py)

    python ~/scripts/mu-silva_ids_to_phyloseq.py ~/scripts/databas/silva119.tax NODE-HITS.txt NODE-IDs.txt

#### If it worked properly, you will have a file called "PHYLOSEQ-TAX-OBJECT.txt"

## 7.  Because my script is naive and it doesn't sort the output of the silva phyloseq object.. we have to do it manually.  If you are reading this and its 2018 and I still haven't fixed it.  thats terrible.  You can open in excel and sort the nodes. But I use emacs to save time.  The file needs to look like this.

    node;Domain;Phylum;Class;Order;Family;Genus;Species;Subsp
    000000022;Bacteria;Actinobacteria;Acidimicrobiia;Acidimicrobiales;Acidimicrobiaceae
    000000028;Bacteria;Actinobacteria;Acidimicrobiia;Acidimicrobiales;Acidimicrobiaceae;Ilumatobacter
    000000036;Bacteria;Actinobacteria;Acidimicrobiia;Acidimicrobiales
    000000042;Bacteria;Bacteroidetes;Sphingobacteriia;Sphingobacteriales;Saprospiraceae
    000000082;Bacteria;Firmicutes;Clostridia;Clostridiales;Peptostreptococcaceae;Fusibacter

## 8.  Ok.  Its R time  We are going to start by entering in this [function](https://github.com/jvineis/med-anvio-workshop/blob/master/create_phyloseq_object.R) (copy and paste)and hope that everything goes great.  Then we will try to run this in R. 
    
    paste the [create_phyloseq_object.R](https://github.com/jvineis/med-anvio-workshop/blob/master/create_phyloseq_object.R) txt into your R terminal.  
    phy <- create_phyloseq_object("path_to_MATRIX-COUNT.txt", "path_to_PHYLOSEQ-TAX-OBJECT.txt", "path_to_metadata.txt")
    plot_bar(phy, "samples")

### Transform into a percent relative abundance

    phy_abund <- transform_sample_counts(phy, function(x) x/sum(x)*100)
    plot_bar(phy_abund, "samples", fill = "Class")

### Maybe we want to look at a particular taxa

    gamma <- subset_taxa(phy_abund, Class=="Gammaproteobacteria")
    plot_bar(gamma, "samples", fill="Order")

### Or a heatmap of the total community

    plot_heatmap(phy_abund, method = "NMDS", distance = "bray", sample.label="samples")
    plot_heatmap(gamma)

### Or ordination

    phy_abund_ord = ordinate(phy_abund, "NMDS", "bray")
    p = plot_ordination(count_prune, count_prune.ord, type = "site", color = "site", shape = "veg" )
    p + geom_point(size = 7, alpha = 0.75)

### There are many other descriptive and analytical operations within phyloseq.  Now you have some data to explore.  Just keep in mind how much data we left behind.  Knowing where you lost data along the way is one of the biggest advantages to processing your data according to this tutorial.

     

    
    