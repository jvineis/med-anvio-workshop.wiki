### 1.  Assign taxonomy to our filtered concatenated merged reads.  This takes a while ~30 mins so I already ran these scripts.

    vsearch --usearch_global sequences-to-oligotype.fa --db ~/scripts/databas/silva119.fa --top_hits_only --blast6out sequences_top_hits.txt
 
#### create a txt file for each of the sequences "sequences_top_hits-ids.txt" and another txt file containing the silva sequence id and the fasta defline of the hit "sequences_top_hits-12.txt".    

    cut -f 1 sequences_top_hits.txt > sequences_top_hits-ids.txt
    cut -f 1,2 sequences_top_hits.txt > sequences_top_hits-12.txt

#### use our little python script to extract the silva taxonomy string for each id assigned to a sequence.  I ran this for us.  It produces a file called PHYLOSEQ-TAX-OBJECT.txt

    python ~/scripts/mu-silva_ids_to_phyloseq.py ~/scripts/databas/silva119.tax sequences_top_hits-12.txt sequences_top_hits-ids.txt
    
### 2.  Extract all sequences matching the genus "Desulfobulbus".  I did this already so we can focus on more important stuff.  You just need to download the "desulfobulbus-padded.fa" from the dropbox

    grep Desulfobulbus PHYLOSEQ-TAX-OBJECT.txt 
    grep Desulfobulbus PHYLOSEQ-TAX-OBJECT.txt > Desulfobulbus-hits.txt
    cut -f 1 -d ";" Desulfobulbus-hits.txt > Desulfo_list.txt
    python ~/scripts/mu-selectseq_from_fasta.py --x sequences-to-oligotype.fa --infile Desulfo_list.txt --outfile desulfobulbus.fa
    o-pad-with-gaps desulfobulbus.fa -o desulfobulbus-padded.fa

### 3.  Now we are ready to oligotype.  Here is a link to some [best practices](http://merenlab.org/2013/11/04/oligotyping-best-practices/)

    entropy-analysis desulfobulbus-padded.fa --quick
    oligotype desulfobulbus-padded.fa desulfobulbus-padded.fa-ENTROPY -M 20 -c 5
    
### 4.  Explore the output.  Did we reach the end?

    
    

    

