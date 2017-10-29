# Here we will look at the SNPs in one of our bins and explore how they change over time. I have not looked into this, so I think that it will be a great exercise.  Lets each pick a high quality bin that we really like.  I will work with Bacteroides fragilis.  Since it is my all time favorite genome

### 1. build the contigs db etc for the bin of interest "Bin_2"

    anvi-split -p PROFILE.db -c p214_contigs.db -C B_fragilis -b Bin_2 -o MAG-B-frag
    ls MAG-B-frag/Bin_2/
 
    AUXILIARY-DATA.h5	
    CONTIGS.db		
    CONTIGS.h5		
    PROFILE.db

    anvi-script-get-collection-info -p MAG-B-frag/Bin_2/PROFILE.db \
                                    -c MAG-B-frag/Bin_2/CONTIGS.db \
                                    -C DEFAULT 
    anvi-interactive -p MAG-B-frag/Bin_2/PROFILE.db \
                     -c MAG-B-frag/Bin_2/CONTIGS.db \

### 2. Now we call the SNVs 

    p214-merged joevineis$ anvi-gen-variability-profile -c MAG-B-frag/Bin_2/CONTIGS.db \ 
                                                      -p MAG-B-frag/Bin_2/PROFILE.db \
                                                      -C DEFAULT -b ALL_SPLITS \
                                                      --min-coverage-in-each-sample 20 \
                                                      --quince-mode \
                                                      -o B-fragilis-SNVs.txt

### 3. To visualize the SNVs after evaluating the output we need another amazing script

     wget https://raw.githubusercontent.com/meren/anvio-methods-paper-analyses/a57b0cee07e9dd6fc59892114f2ad5bb9df78215/SHARON_et_al/VARIABILITY_REPORTS/02_GEN_FIGURE_SUMMARY.R -O visualize-SNVs.R
    chmod +x visualize-SNVs.R

### 4. We also need to calculate SNP density

    anvi-gen-variability-profile -c MAG-B-frag/Bin_2/CONTIGS.db \
                               -p MAG-B-frag/Bin_2/PROFILE.db \
                               -C DEFAULT \
                               -b ALL_SPLITS \
                               -o B-fragilis-SNV-density.txt

### 5. To create a pdf of the SNP profiles among samples we can run the script below where "300" represents the number of randomly selected SNP sites to examine and "5089354" is the size of the genome

    $ ./visualize-SNVs.R B-fragilis-SNVs.txt B-fragilis-SNV-density.txt 300 5089354

### 6. Look into [DESMAN](https://github.com/chrisquince/DESMAN#installation) for strain level deconvolution 

### 7. We can also explore the SAAV (single amino acid variation).



