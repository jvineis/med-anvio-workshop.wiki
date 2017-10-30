### 1.  Assign taxonomy to our filtered concatenated merged reads 

    vsearch --usearch_global sequences-to-oligotype.fa --db ~/scripts/databas/silva119.fa --top_hits_only --blast6out sequences_top_hits.txt

### 2.  Extract all sequences matching the genus ""

    