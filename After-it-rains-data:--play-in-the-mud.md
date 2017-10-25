# Anvio and MED tutorials
## Software and Tutorial Information
### Required Software - Installation instructions
1. [Oligotyping (MED)](http://merenlab.org/2014/08/16/installing-the-oligotyping-pipeline/)
Here are my recommendations for install. You may need to install [virtualenv](https://virtualenv.pypa.io/en/stable/installation/) to get going

Enter the following information into your [terminal](https://www.iterm2.com/) - this is a great terminal emulator
    
    virtualenv -p python2.7 ~/virtual-envs/oligotyping-master
    source ~/virtual-envs/oligotyping-master/bin/activate
    mkdir -p ~/github/
    cd ~/github/
    git clone https://github.com/merenlab/oligotyping.git
    cd oligotyping
    pip install -r requirements.txt
    deactivate

    echo 'export PYTHONPATH=$PYTHONPATH:~/github/oligotyping' >> ~/virtual-envs/oligotyping-master/bin/activate
    echo 'export PATH=$PATH:~/github/oligotyping/bin' >> ~/virtual-envs/oligotyping-master/bin/activate
    echo 'alias oligotyping-activate-master="source ~/virtual-envs/oligotyping-master/bin/activate"' >> ~/.bash_profile
    echo 'cd ~/github/oligotyping/ && git pull && cd -' >> ~/virtual-envs/oligotyping-master/bin/activate
    source ~/.bash_profile

    mkdir -p ~/.matplotlib
    echo 'backend: Agg' >> ~/.matplotlib/matplotlibrc

2. [Anvi'o](http://merenlab.org/2016/06/26/installation-v2/) - I prefer the virtual environment approach but this is up to you.  Many people like [Homebrew](http://merenlab.org/2016/06/26/installation-v2/#painless-installation-with-homebrew) 

3.  [Illumina utilities](https://github.com/merenlab/illumina-utils#installing) - I use the virtual env approach here as well.

## Now we are ready to play with some real sequence data. Download the 16S rRNA gene sequences from [here]() and the barcode to index file [here]()
1. Make a directory for the 16S tutorial.

    mkdir ~/med-tutorial-16S

2. Copy the data to this location and unzip the files: These are MiSeq data 250bp reads that are "mergable"

    gunzip *.gz

3. Demultiplex the data

    mkdir demultiplex

    iu-demultiplex -s barcode_to_sample.txt --r1 Undetermined_S0_L001_R1_001.fastq --r2 Undetermined_S0_L001_R2_001.fastq --index Undetermined_S0_L001_I1_001.fastq -o demultiplexed -x

4.  Generate a configs file for each sample

    cd demultiplexed

    iu-gen-configs 00_DEMULTIPLEXING_REPORT

5.  Merge the reads (or quality filter)

    ls *.ini | sed 's/\.ini//g' > samples.txt
    for i in `cat samples.txt`; do iu-merge-pairs $i'.ini' -o $i'-merged' --enforce-Q30-check; done



make a list of your sample names
 
    ls *.fastq 




