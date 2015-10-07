### Installing Anaconda
http://docs.continuum.io/anaconda/install  
Say yes when it asks if you want to add Anaconda to your .bashrc path. This will allow you to type "conda" in your terminal, without having to be in conda's bin folder. If you didn't, or don't have permission to do it, you can add this line to your ~/.bashrc file later (use sudo nano ~/.bashrc to open it):

    export PATH="/home/username/anaconda/bin:$PATH"

Be sure to take the conda test drive.

**Small Hack**  
This adds the system python packages to the root conda environment

    conda develop /usr/lib/python2.7/dist-packages


### Create a virtual environment
Create a virtual environment to handle all of the python packages that we are using. 

    conda create --name cops_and_robots python

This will create a new virtual environment with python 2.7.
After this, we can add our dependencies.  Go into your virtual environment:

    source activate cops_and_robots

Then install numpy, shapely, pandas, scipy, matplotlib, pyyaml, pyserial, pytest, descartes, cvxopt, pytables

    conda install numpy shapely pandas scipy matplotlib pyyaml pyserial pytest cvxopt pytables
    conda install -c https://conda.anaconda.org/rsignell descartes

To exit a virtual environment, type:
 
    source deactivate
    
### Adding github repositories
Create a directory to work from. Inside, clone each git repo you need. For example, 

    cd /home/matt/
    mkdir code
    cd code
    git clone https://github.com/COHRINT/cops_and_robots.git
    git clone https://github.com/COHRINT/cohrint_core.git

Change your git branch to the iccps branch:

    cd PATH/TO/code/cops_and_robots/src
    git checkout iccps

To add a repo to python path, use
    
    conda develop PATH/TO/ADD

For example,     

    # Activate the virtual environment if your not in it already
    source activate cops_and_robots
    # Add the src folder
    conda develop /home/matt/code/cops_and_robots_ros/src # For Cops and Robots experiment code

