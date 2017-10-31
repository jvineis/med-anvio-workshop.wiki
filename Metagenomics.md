#  Example of Anvio metagenomics workflow  There is a way better and more comprehensive tutorial [here](https://www.dropbox.com/sh/cnev4zkfkcgjrrt/AADWa-lser2iOkrivK_GOg7ta/metagenomics?dl=0)
## The input for this example can be found [here](https://www.dropbox.com/home/med-anvio-workshop/metagenomics)
## Step one is to download these files to a directory somewhere like here ~/Documents/med-anvio-workshop-metagenomics/
## The data we are working with is a meta assembly of three samples obtained from patients with IBD.  The total reads going into the assembly was about 145,000,000 merged reads.  I mapped back each of the individual datasets to the assembly using CLC genomics workbench.  

### 1. We are going to skip this step, but this is how you would generate a contigs database using a bash script that looks like the one below.  It takes quite a while.  Maybe an hour for this assembly which is 90,000,000 contiguous bases.  Lets consider making a bash script to keep track of everything.   

    anvi-gen-contigs-database -f p214_contigs.fa -o p214_contigs.db 
    anvi-run-hmms -c p214_contigs.fa
    
#### if you have errors associated with your headers that anvio doesn't like (when you are working with your own data). You can try this on your fasta file.  In this case its called "contigs.fa"
    
    anvi-script-reformat-fasta contigs.fa -o contigs-fixed.fa -l 0 --simplify-names

### 2. We are going to skip this step too, but this is how I would generate the initialized bam files that are ready for anvio input.

#### first make a list of your sample names based on the bam files in the directory.  My samples are called p6M-Raw.bam, p7M-Raw.bam, p8M-Raw.bam.  To create a list of samples that can be useful for processing I usually do something like this

    ls *Raw.bam | cut -f 1 -d "-" > samples.txt

##### The file looks like this

    p6M
    p7M
    p8M 

#### To initialize each of the bam files.  I ran this already

    for i in `cat samples.txt`; do anvi-init-bam $i'-Raw.bam'; done

### 3.  Now you can profile your samples.  This is going to create the profile database for each sample. This is what the bash script would look like.  I ran this for us..

You have to create a database for each sample separately and then merge them.

    #!/bin/bash
    anvi-activate-v3
    for i in `cat samples.txt`
    do
        anvi-profile -c p214_contigs.db -i "$i".bam -T 30 -o "$i"-profile -W
    done

#### This is what it would look like on the command line

    for i in `cat samples.txt`; do anvi-profile -c p214_contigs.db -i $i'.bam' -T 30 -o $i'-profile' -W; done

Note how in the bash script has double quotes around the variable, while running in the command line has single quotes around the string.

### 4.  Merge the profiles

    anvi-merge *profile/PROFILE.db -c p214_contigs.db -o p214-merged

### 5. We can also add some functional genes and taxonomy using the following commands.  You can add information to the contigs database any time which is great.

#### Here is how to generate taxonomy for your gene calls with [centrifuge](http://merenlab.org/2016/06/18/importing-taxonomy/#centrifuge-output).  It can be a little tricky to install, so maybe we can focus on this at some point during a break.  I think it adds a lot to the analysis. I ran this for our contigs database
   
    anvi-get-dna-sequences-for-gene-calls -c p214_contigs.db -o gene-calls.fa # exports the genes for taxonomic assignment
    centrifuge -f -x $CENTRIFUGE_BASE/p+h+v/p+h+v gene-calls.fa -S centrifuge_hits.tsv # run centrifuge on the gene calls
    anvi-import-taxonomy -c p214_contigs.db -i centrifuge_report.tsv centrifuge_hits.tsv -p centrifuge # import the taxonomy 



#### There are many ways to add functional annotation to the genes contained in your contigs.db. [COG](ttps://www.ncbi.nlm.nih.gov/COG/) annotation can be imported using [anvi-run-ncbi-cogs](http://merenlab.org/2016/10/25/cog-annotation/) There is more information [here](http://merenlab.org/2016/06/22/anvio-tutorial-v2/#anvi-run-ncbi-cogs) certainly not the only way [Prokka](https://github.com/tseemann/prokka) and [Interproscan](http://www.ebi.ac.uk/interpro/download.html) are others that are compatible with anvio. If formatted properly, any functional annotation is compatible with anvio. and I have done this for us already. so lets look at the commands that I used to generate these and move on.

    anvi-run-ncbi-cogs -c p214_contigs.db --num-threads 20 

Looking at gene orthologs and seeing if a match in NCBI.

### 6. Lets take a look at the expected number of genomes

    anvi-display-contigs-stats p214_contigs.db

This displays the number of single copy genes in your data, which can be an indication of the number of genomes in your sample.

#### we can use this information to make a better guess at how many clusters are there.    

    anvi-cluster-with-concoct -c p214_contigs.db -p PROFILE.db --num-clusters 30 -C concoct_30

When you are profiling, you have to determine the minimum length for your contigs.

### 7.  We will work together to create metagenomic assembled genomes.  

    anvi-interactive -c p214_contigs.db -p PROFILE.db

### 8.  We can add some samples information which will make our tree pretty.

    http://merenlab.org/2015/11/10/samples-db/

##### get the sample names 
   
    sqlite3 p214_contigs.db 'select value from self where key = "samples";'

### 8.  We can summarize a collection without using the visualization

    anvi-summarize -p SAMPLES-MERGED/PROFILE.db -c p214_contigs.db -o SAMPLES-SUMMARY -C CONCOCT   

### 9.  Visualize through a server.  Here is an example were the server example is mine

    ssh -L 8080:localhost:8080 jvineis@server
    cd /workspace/jvineis/p214-for-workshop/
    module load python/3.6.3-201710101533
    anvi-interactive -c p214_contigs.db -p p214-merged/PROFILE.db --server-only -P 8080 

#### then go to your browser and do this.. It just feels so good to not have to move a bunch of files around.  Doesn't it.

    http://localhost:8080 

   

    
    