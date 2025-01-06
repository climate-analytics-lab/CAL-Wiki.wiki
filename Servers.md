# **CAL Computing and Servers**

## **Training guides**

* Github: [https://foundations.projectpythia.org/foundations/getting-started-github.html](https://foundations.projectpythia.org/foundations/getting-started-github.html)  
* The Software Carpentry organisation have some great introductory Python lessons: [https://software-carpentry.org/lessons/](https://software-carpentry.org/lessons/)

## **Compute resources**

We have access to a wide range of compute resources depending on your need. For traditional high performance computing (HPC;e.g. for running climate models) take a look at SDSC and NCAR.

### **SDSC Expanse**

Local HPC that can run medium size climate model jobs. SDSC resources such as Expanse and Triton: [https://sdsc.edu/services/hpc/hpc\_systems.html](https://sdsc.edu/services/hpc/hpc_systems.html)

### **NCAR JupyerHub**

NCAR Hosted JupyterHub which has convenient access to lots of climate model data.

Link: [http://jupyterhub.hpc.ucar.edu/](http://jupyterhub.hpc.ucar.edu/)

Use ‘Casper Login’ for quick / simple tasks, and ‘Casper PBS’ for larger jobs

### **Cosmogramma**

Shared data analysis machine at SIO. Can also be reached through a Globus endpoint for large data transfers.

Name: cosmogramma.ucsd.edu

Address: 169.228.228.7

Note, you need to be on a VPN to access this.

### **DG-X** 

New ML machine at CSE, includes 8xA100s that we share with Jingbo Shang’s Lab.

Name: ds-serv8.ucsd.edu

Port: 31849

e.g.: 

ssh \-p 31849 \<username\>@ds-serv8.ucsd.edu


### **Nautilus shared computing cluster**

[https://portal.nrp-nautilus.io/](https://portal.nrp-nautilus.io/)

Namespace: climate-analytics

**WARNING**, do not use ‘sleep’ in your pods to keep them alive \- you will be banned (permanently)\! Use existing JupyterHub services for running Jupyter.

## **Using jupyter on remote machines**

### **Login to machine using port forwarding**

You choose the port \# – just make sure it’s the same throughout. The port number should be larger than 1024 and smaller than 64000, otherwise you’ll get errors.

\- if using on more than one machine (cosmogramma and SDSC) make sure the port \# is unique\!

ssh \<username\>@\<server\> \-XY \-A \-L \<port\>:localhost:\<port\>

If necessary, you can tunnel through a login machine to get access:

‘ssh \-A \-XY username@jasmin-login1.ceda.ac.uk \-L \<port\>:localhost:\<port\> \-t ' ssh \<username\>@\<analysis\_server\>.ceda.ac.uk \-XY \-L \<port\>:localhost:\<port\>’ ‘

NB if you want to add the above to a .bashrc alias you need to escape the second set of ‘ like:

alias XXX=’ssh \-A \-XY username@jasmin-login1.ceda.ac.uk \-L \<port\>:localhost:\<port\> \-t ‘\\’’ ssh \<username\>@\<analysis\_server\>.ceda.ac.uk \-XY \-L \<port\>:localhost:\<port\>’\\’’’

### **Install the necessary conda packages**

If not yet installed, download and install miniconda:

* Download the bash installation package:

wget [https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86\_64.sh](https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86.sh)  
	

* Install the package: bash Miniconda3-latest-Linux-x86\_64.sh  
  * When it says run conda init say yes \- this will set up a path for conda in your bashrc file

Then use  ‘conda install’ to install the modules/packages that you need, e.g.:

* numpy / xarray / netCDF4 / matplotlib   
* Jupyterlab  
* nb\_conda\_kernels

conda install \-c conda-forge xarray netcdf4 jupyterlab ipykernel nb\_conda\_kernels

conda create \-n \<env\_name\> \-c conda-forge …

### **Run Jupyterlab**

Set password for jupyter with:

jupyter notebook password

 Run Jupyterlab:

jupyter lab \--no-browser \--port=xxxxx

Just copy and paste the http link the terminal gives you or .. 

Open in browser:

http://localhost:xxxxx/lab

.. and enter password (if you did that step) or token shown on terminal

### **A few additional helpful things for Jupyter notebooks in general:**

#### **Using Screen**

In the terminal, if you type screen it will open a new ‘tab’ that stays open and running when you log off the server/computer/turn off your computer.

If you then type (in the screen):

jupyter notebook \--no-browser \--port=xxxx

It will keep the notebook open when you log off.

Useful screen things:

* When you’re in the screen you can detach from it (but keep it running) but pressing ctr+a+d  
* You can completely close (or kill) the screen by pressing ctr+a+k, then pressing y  
* Once you’ve detached from the screen you can reattach by typing screen \-r (if you have more than one screen open this will give you a list of screens, then just type in the screen \-r id, e.g. screen \-r 8631.pts-6.cumulus)

#### **Install conda packages to the environments from within a notebook:**

 \! conda install \-c conda-forge \--yes …

#### **Set width of cells to the entire browser window:**

from IPython.core.display import display, HTML

display(HTML("\<style\>.container { width:100% \!important; }\</style\>"))

#### **Set inline figure format to svg (vector graphics, thus zoomable without blurring)**

%config InlineBackend.figure\_format \= 'svg'

## **Useful Python packages**

### **Climate data**

* **xarray** \- Powerful pandas like interface to multi-dimensional datasets that can do out-of-memory and parallel computations easily.

### **Plotting**

* **Seaborn \-** makes pretty plots

### **Machine learning**

* **scikit-learn \-** Useful machine learning package for off-the-shelf implementations

### **Miscellaneous**

* **metpy** \- Useful meteorological functions (e.g. CAPE and potential temperature) and data reading routines  
* **geopandas \-** Useful for dealing with geometric areas, shapefiles and other GIS data