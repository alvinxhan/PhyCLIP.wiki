## Installing PhyCLIP on Linux

PhyCLIP is installed on Linux-based operating system by building from source. There are currently two distributions of PhyCLIP depending on the user's accessibility to available linear programming (LP) solvers (i.e. GLPK or Gurobi). GLPK is available as a free open-source package while the commercial Gurobi optimizer provides free academic licenses for university users.  

### Step 1. Obtain prerequisites. 
You will need the following software installed before building PhyCLIP and GLPK from source: 
* gcc (>v4.8.1, C++11 supported)
* make
* autoconf 
* automake
* libtool
* pkg-config
* Python (We reccomend the Anaconda distirbution of Python, see below)

All of the above prerequisite software, except Python, can be obtained via apt-get on Ubuntu and other Debian Linux distributions:
```
sudo apt-get install build-essential autoconf automake libtool pkg-config
```

### Step 2. Download and install LP solvers 

#### GLPK
The most recent version of GLPK (available as a tarball, ```glpk-x.y.tar.gz``` where ```x.y``` is the version number) can be downloaded from https://ftp.gnu.org/gnu/glpk/ or from some other mirror sites (details on https://www.gnu.org/software/glpk/). 

```
cd <path/to/folder/with/glpk-tarball>
tar xf glpk-x.y.tar.gz
cd glpk-x.y 
./configure
sudo make install
```

If you followed the instructions above, the glpk header (```glpk.h```) and library (```libglpk.a```, and on systems which support shared libraries ```libglpk.so``` as well) required by PhyCLIP would be installed in '/usr/local/include' and '/usr/local/lib' respectively. You should be the root user or a superuser to enter the ```sudo make install``` command.

If you do not have superuser privilege, you can change the default installation prefix ('/usr/local') to your home directory by ```./configure --prefix=$HOME``` followed by ```make install```. In that case, you will find the header and library files in '$HOME\include' and '$HOME\lib' instead.

#### Gurobi 
If you are a university user, you can visit http://www.gurobi.com/registration/academic-license-reg to register and obtain a free full-featured academic license. 

The PhyCLIP-Gurobi distribution uses the Python interface of Gurobi. We recommend that you install Anaconda (https://www.anaconda.com/), a freemium open-source distribution of Python from which you can download and integrate the Gurobi package easily. Instructions are as follows: 

1. Go to https://www.anaconda.com/download/#linux to download the appropriate anaconda installer for Python. 

2. Assuming you are using a 64-bit Linux, install anaconda version ```x.y.z```  after you have downloaded the installer:   
```
bash Anaconda2-x.y.z-Linux-x86_64.sh
```

3. Check that you have successfully installed anaconda by opening a new terminal and type ```python --version```. If you have downloaded Python 2.x, you should see: 
```
Python 2.x :: Anaconda custom (64-bit)
```

4. Install Gurobi into Anaconda
```
conda config --add channels http://conda.anaconda.org/gurobi
conda install gurobi
```

5. Install your Gurobi license.  
After registering and requesting for an academic license, you will be brought to a license detail page with instructions to install your gurobi license. Note that you will need to be connected to the internet from a recognized academic domain to successfully install it. Visit [here](http://www.gurobi.com/documentation/7.5/quickstart_linux/retrieving_and_setting_up_.html#section:RetrieveLicense) and [here](http://www.gurobi.com/documentation/7.5/quickstart_linux/retrieving_a_free_academic.html#subsection:academiclicense) for more details. 

### Step 3: Build PhyCLIP from source. 
#### PhyCLIP-GLPK 
If you have installed the glpk header and library files in the default '/usr/local' folders: 
```
cd phyclip-master/glpk/
make 
```
Otherwise, compile the executable with arguments of the folder paths where glpk.h and libglpk.a were installed.  
```
cd phyclip-master/glpk/
g++ -g -Wall -std=c++11 phyclip_glpk.cpp -I <path/to/folder/glpk.h> -L <path/to/folder/libglpk.a> -lglpk -lm -o phyclip_glpk
```
If you have used $HOME as your prefix earlier, the arugments will be ```-I $HOME/include -L $HOME/lib```.   

After compiling, you will generate the ```phyclip_glpk``` executable.

#### PhyCLIP-Gurobi
```
cd phyclip-master/gurobi/
make
```