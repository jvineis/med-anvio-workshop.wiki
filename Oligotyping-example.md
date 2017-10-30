### 1.  Assign taxonomy to our filtered concatenated merged reads 

    vsearch --usearch_global sequences-to-oligotype.fa --db ~/scripts/databas/silva119.fa --top_hits_only --blast6out sequences_top_hits.txt
    cut -f 1 sequences_top_hits.txt > sequences_top_hits-ids.txt
    cut -f 1,2 sequences_top_hits.txt > sequences_top_hits-12.txt

#### use our little python script to extract the silva taxonomy string for each id assigned to a sequence    

    python ~/scripts/mu-silva_ids_to_phyloseq.py ~/scripts/databas/silva119.tax sequences_top_hits-12.txt sequences_top_hits-ids.txt
    
### 2.  Extract all sequences matching the genus "Desulfobulbus"

    grep Desulfobulbus PHYLOSEQ-TAX-OBJECT.txt 
    grep Desulfobulbus PHYLOSEQ-TAX-OBJECT.txt > Desulfobulbus-hits.txt
    cut -f 1 -d ";" Desulfobulbus-hits.txt > Desulfo_list.txt
    python ~/scripts/mu-selectseq_from_fasta.py -x sequences-to-oligotype.fa 
    python ~/scripts/mu-selectseq_from_fasta.py --x sequences-to-oligotype.fa --infile Desulfo_list.txt --outfile desulfobulbus.fa

