# Now we are ready to play with some real sequence data. Download the 16S rRNA gene sequences and the barcode to index file located [here](https://www.dropbox.com/home/med-anvio-workshop/rRNA16S)
## 1. Make a directory for the 16S tutorial.

    mkdir ~/Documents/med-tutorial-16S

## 2. Copy the data to this location and unzip the files: These are MiSeq data 250bp reads that are "mergable"

    gunzip *.gz

## 3. Demultiplex the data

    mkdir demultiplex

    iu-demultiplex -s barcode_to_sample.txt --r1 Undetermined_S0_L001_R1_001.fastq --r2 Undetermined_S0_L001_R2_001.fastq --index Undetermined_S0_L001_I1_001.fastq -o demultiplexed -x

## 4.  Generate a configs file for each sample

    cd demultiplexed

    iu-gen-configs 00_DEMULTIPLEXING_REPORT

## 5.  Merge the reads (or quality filter)

    ls *.ini | sed 's/\.ini//g' > samples.txt

    for i in `cat samples.txt`; do iu-merge-pairs $i'.ini' -o $i'-merged' --enforce-Q30-check; done

## 6.  Filter the merged reads that have more than three mismatches

    for i in `cat samples.txt`; do iu-filter-merged-reads $i'-merged_MERGED' -m 3; done

### You should now have a directory with merged and quality filtered data! Well done!  The next step is to run some kind of bioinformatics analysis.  If these are 16S rRNA gene sequences.. Its time to MED/oligotype.
