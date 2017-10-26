# Anvio and MED tutorials
## Software and Tutorial Information
### Required Software - Installation instructions
## 1. [Oligotyping (MED)](http://merenlab.org/2014/08/16/installing-the-oligotyping-pipeline/)
Here are my recommendations for install. You may need to install [virtualenv](https://virtualenv.pypa.io/en/stable/installation/) to get going

### Enter the following information into your [terminal](https://www.iterm2.com/) - this is a great terminal emulator
    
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

## 2. [Anvi'o](http://merenlab.org/2016/06/26/installation-v2/) - I prefer the virtual environment approach but this is up to you.  Many people like [Homebrew](http://merenlab.org/2016/06/26/installation-v2/#painless-installation-with-homebrew) 

## 3.  [Illumina utilities](https://github.com/merenlab/illumina-utils#installing) - I use the virtual env approach here as well.

## 4.  All third party software is pretty much optional, but the workshop might be more valuable if you have these installed.
See the [anvio third party software](http://merenlab.org/2016/06/18/installing-third-party-software/).

## 5.  [Gephi]( https://gephi.org/users/download/) is also nice for visualization

## 6.  [Phyloseq](https://joey711.github.io/phyloseq/install.html) is great to explore 16S data



