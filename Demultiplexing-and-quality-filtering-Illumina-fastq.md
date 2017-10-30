# Now we are ready to play with some real sequence data. Download the 16S rRNA gene sequences and the barcode to index file located [here](https://www.dropbox.com/sh/cnev4zkfkcgjrrt/AABfkJqyQUqicZZLXWCR3g9va?dl=0)
## 1. Make a directory for the 16S tutorial.

    mkdir ~/Documents/med-tutorial-16S

## 2. Copy the each of the zipped data files and the  to this location and unzip the files: These are MiSeq data 250bp reads that are "mergable"

    mv ~/Downloads/rRNA16S.zip ~/Documents/med-tutorial-16S
    unzip rRNA16S.zip
    gunzip *.gz

###These files were demultiplexed from and entire raw MiSeq run.. I didn't think that anyone wanted to wait for the entire run to download, so I demultiplexed for us like this.  its always nice to look at what the command is doing and make sure you understand whats happening.  Most software has a help menu which you can access with a "-h" or a "-help" flag.

    iu-demultiplex -h

    mkdir demultiplex # We won't use this directory, because we are skipping this step, but I usually make a directory to separate my raw data from my demultiplexed data.

    iu-demultiplex -s barcode_to_sample.txt --r1 Undetermined_S0_L001_R1_001.fastq --r2 Undetermined_S0_L001_R2_001.fastq --index Undetermined_S0_L001_I1_001.fastq -o demultiplexed -x

## 3.  Generate a configs file for each sample.  The 00_DEMULTIPLEXING_REPORT was created by the iu-demultiplex command

    iu-gen-configs 00_DEMULTIPLEXING_REPORT

## 4.  Merge the reads (or quality filter)

    ls *.ini | sed 's/\.ini//g' > samples.txt  # "ls" lists all file that end with an .ini, "sed" is a find and replace tool, and the ">" creates 

    gunzip *.ini # we have to unzip the fastq files to run the following code

    for i in `cat samples.txt`; do iu-merge-pairs $i'.ini' -o $i'-merged' --enforce-Q30-check; done

#### remember that you can look at files with the commands "more", "less", "head", "tail".  For example.
    
    more 1DPreDNA-merged_STATS

## 5.  Filter the merged reads that have more than three mismatches

    for i in `cat samples.txt`; do iu-filter-merged-reads $i'-merged_MERGED' -m 3; done

### You should now have a directory with merged and quality filtered data! Well done!  The next step is to run some kind of bioinformatics analysis.  If these are 16S rRNA gene sequences.. Its time to MED/oligotype.