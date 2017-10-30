# Now we are ready to play with some real sequence data. Download the 16S rRNA gene sequences and the barcode to index file located [here](https://www.dropbox.com/sh/cnev4zkfkcgjrrt/AADWa-lser2iOkrivK_GOg7ta/metagenomics?dl=0)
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
### The configs file will tell our pipeline which paired reads go together.

    iu-gen-configs 00_DEMULTIPLEXING_REPORT

## 4.  Merge the reads (or quality filter)
In this sequencing design, the fragments are 270 bp and they have 150 paired-end reads. The `iu-merge-pairs` function will merge overlapping reads and the `enforce-Q30-check` will trim low quality scores on the non-overlapping part of the reads. Note that if your fragments are larger and the paired end reads do not overlap, then the reads will stay independent and you will have to do your own quality trimming 

    ls *.ini | sed 's/\.ini//g' > samples.txt  # "ls" lists all file that end with an .ini, "sed" is a find and replace tool, and the ">" creates a new file. We are finding "*\.ini" and replacing it with "", use forward slash before because unix hates dots

    gunzip *.ini # we have to unzip the fastq files to run the following code

    screen # opening a screen will allow merging to happen in the background even if your computer falls asleep

    for i in `cat samples.txt`; do iu-merge-pairs $i'.ini' -o $i'-merged' --enforce-Q30-check; done

The merging is only working for overlapping reads, which is what we are doing today. However if the merging doesn't happen because the pairs don't overlap, then you would just use quality filtering and visualize with iu-filter-quality-minoche, there is also iu-filter-quality-bokulich from the illumina-utils. We aren't doing this today because we will be merging. `enforce-Q30-check` is looking at quality on the ends, not just where the reads are overlapping. The script is looking at the correlation in the early part of the reads to see if the whole read is going to suck.

#### remember that you can look at files with the commands "more", "less", "head", "tail".  For example.
    
    more 1DPreDNA-merged_STATS

* FAILED are reads that failed to merge
* FAILED_Q30 are reads that failed quality check
* FAILED_WITH_Ns whether you get rid of reads with Ns
* MERGED success! If you inspect this file, you will see that it specifies the number of mismatches for a single read. If there is a mismatch, it takes the read for which the quality score is highest. The stats file gives more information.
* MISMATCHES_BREAKDOWN mismatches found in merged region between reads

## 5.  Filter the merged reads that have more than three mismatches

    for i in `cat samples.txt`; do iu-filter-merged-reads $i'-merged_MERGED' -m 3; done

### You should now have a directory with merged and quality filtered data! Well done!  The next step is to run some kind of bioinformatics analysis.  If these are 16S rRNA gene sequences.. Its time to MED/oligotype.