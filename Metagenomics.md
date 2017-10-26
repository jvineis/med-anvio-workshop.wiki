#  Example of Anvio metagenomics workflow
## The input for this example can be found [here](https://www.dropbox.com/home/med-anvio-workshop/metagenomics)
## Step one is to download these files to a directory somewhere like here ~/Documents/med-anvio-workshop-metagenomics/
## The data we are working with is a meta assembly of three samples obtained from patients with IBD.  The total reads going into the assembly was about 145,000,000 merged reads.  I mapped back each of the individual datasets to the assembly using CLC genomics workbench.  

### 1. We are going to skip this step, but this is how you would generate a contigs database using a bash script that looks like the one below.  It takes quite a while.  Maybe an hour for this assembly which is 90,000,000 contiguous bases. 

    #!/bin/bash
    anvi-gen-contigs-database -f p214_contigs.fa -o p214_contigs.db 
    anvi-run-hmms -c p214_contigs.fa
    
### 2. We are going to skip this step too, but this is how I would generate the initialize bam files that are ready for anvio input.
#### first make a list of your sample names based on the bam files in the directory.  My samples are called p6M-Raw.bam, p7M-Raw.bam, p8M-Raw.bam.  To create a list of samples that can be useful for processing I usually do something like this

    ls *Raw.bam | cut -f 1 -d "-"

### 3.  Now you can profile your samples

    #!/bin/bash
    module load python/3.6.3-201710101533

    for i in `cat samples.txt`
    do
        anvi-profile -c p214_contigs.db -i "$i".bam -T 30 -o "$i"-profile -W
    done

### 4.  Merge the profiles

    anvi-merge *profile/PROFILE.db -c p214_contigs.db -o p214-merged

#### 5. We can also add some functional genes and taxonomy using the following commands.  You can add information to the contigs database any time which is great.  

#### Here is how to generate taxonomy for your gene calls with [centrifuge](http://merenlab.org/2016/06/18/importing-taxonomy/#centrifuge-output)
    