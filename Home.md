### Anvio and MED tutorials
## Software and Tutorial Information
# Required Software - Installation instructions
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

Anvi'o and MED have excellent tutorials of their own and we will reference them throughout our workshop.
