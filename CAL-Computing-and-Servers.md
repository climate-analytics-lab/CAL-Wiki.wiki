# **Compute resources**

We have access to a wide range of compute resources depending on your need. For traditional high performance computing (HPC;e.g. for running climate models) take a look at SDSC and NCAR.

## **SDSC Expanse**

Local HPC that can run medium size climate model jobs. SDSC resources such as Expanse and Triton: [https://sdsc.edu/services/hpc/hpc\_systems.html](https://sdsc.edu/services/hpc/hpc_systems.html)

## **NCAR JupyerHub**

NCAR Hosted JupyterHub which has convenient access to lots of climate model data.

Link: [http://jupyterhub.hpc.ucar.edu/](http://jupyterhub.hpc.ucar.edu/)

Use ‘Casper Login’ for quick / simple tasks, and ‘Casper PBS’ for larger jobs

## **Cosmogramma**

Shared data analysis machine at SIO. Can also be reached through a Globus endpoint for large data transfers.

Name: cosmogramma.ucsd.edu

Address: 169.228.228.7

Note, you need to be on a VPN to access this.

## cal-gpu1: the lab GPU server

cal-gpu1 is our own GPU server for JCM runs, machine learning and data analysis. It has six NVIDIA RTX PRO 6000 Blackwell GPUs (96 GB each), 128 CPU cores and 1.5 TB of memory. The lab's `/cal-data` storage is available on it.

**Log in:** `ssh <UCSD username>@cal-gpu1.ucsd.edu`, from campus or over the UCSD VPN. The lab folders need you to be in the `ca-lab` group; ask Duncan if you aren't.

**Key points**
- **Nothing is backed up.** Push code to GitHub and copy results worth keeping to `/cal-data`.
- **Choose your GPU.** Run `gpustat` to see what's free, then set `CUDA_VISIBLE_DEVICES`. Otherwise your job can take memory on all six.
- **Put large output in `/scratch/ca-lab/$USER`.** Keep code and conda environments in your home folder, and avoid large files in `/tmp`, which uses the machine's memory.
- **There's no queue.** Tell the lab before using more than two GPUs, or any GPU for more than a day.
- **JCM users: stay on JAX 0.10 for now.** Newer versions give wrong results on these GPUs until [this fix](https://github.com/climate-analytics-lab/jax-gcm/pull/1294) is merged.
- **Expect monthly updates,** with notice. Tell Duncan early if you have a long run going.

The full guide, including setup steps, is on the machine: `/opt/ca-lab/README.md`.

## **DG-X** 

ML machine at CSE that we share with Jingbo Shang’s Lab. There is no job scheduler: everyone logs in to the same machine and runs jobs directly, so please read [Sharing the GPUs](#sharing-the-gpus) before you start.

Name: ds-serv8.ucsd.edu

Port: 31849

e.g.: 

`ssh -p 31849 <username>@ds-serv8.ucsd.edu`

### **Hardware and software**

| | |
|---|---|
| GPUs | 8 x NVIDIA A100, 80 GB each |
| CPUs | 2 x AMD EPYC 7713 (128 cores, 256 threads) |
| Memory | 4 TB |
| Storage | 49 TB for home directories (`/data`), 14 TB fast scratch (`/scr`) |
| OS | Ubuntu 22.04 |
| CUDA | NVIDIA driver 535 (CUDA 12.2); toolkits in `/usr/local/cuda-12.2` and `/usr/local/cuda-11.8` |

`tmux`, `screen`, `nvtop` and `gpustat` are installed. Python is not managed centrally: install your own conda / micromamba environments in your home directory (see [Install the necessary conda packages](#install-the-necessary-conda-packages) below).

### **Logging in for the first time**

1. Ask Duncan for an account. You will be given a username and a temporary password.
2. Log in with the temporary password:

   `ssh -p 31849 <username>@ds-serv8.ucsd.edu`

   If the connection times out from off campus, connect to the UCSD VPN and try again.
3. You are told that you must change your password. Enter the temporary password once more (`Current password`), then your new password twice. The password has to pass a basic strength check (at least 8 characters, not based on a dictionary word or your username).
4. The connection closes as soon as the password is changed. Log in again with your new password.

To save typing the port every time, add an entry to `~/.ssh/config` on your own computer:

```
Host dgx
    HostName ds-serv8.ucsd.edu
    Port 31849
    User <username>
```

and, optionally, install an SSH key so you are not asked for the password (`ssh-keygen` first if you do not have a key yet):

`ssh-copy-id -p 31849 <username>@ds-serv8.ucsd.edu`

After that, `ssh dgx` is enough.

### **Where to put things**

| Path | What it is | Use it for |
|---|---|---|
| `/home/<username>` | Your home directory. It is a link to `/data/<username>`, so the two paths are the same place. | Code, environments, and results you want to keep. |
| `/data/climate-analytics-lab-shared` | Datasets shared by the lab (e.g. ERA5, MERRA2, ClimateBench, model ensembles, satellite data). | Check here before downloading a dataset again; put datasets here that others will use. |
| `/scr/<username>` | Temporary scratch space on a fast NVMe drive. | Large intermediate files, checkpoints, caches, anything you can regenerate. |
| `/tmp` | The small system disk. | Small temporary files only. |

- **`/data` is shared by everyone on the machine and is regularly close to full.** Check what you are using with `du -sh ~` and what is left with `df -h /data /scr`, and delete or move what you no longer need. Old conda environments, package caches and model checkpoints are the usual culprits.
- **Scratch is temporary.** `/scr` is a single drive with no redundancy and no backup, so treat anything there as something you could lose at any time. Nothing is deleted automatically, so clean up after yourself. Ask Duncan to create `/scr/<username>` if you do not have one.
- **Do not write large files to `/tmp`**: it is on the system disk, and filling that disk breaks the machine for everyone. Point temporary files and caches at scratch instead, e.g. `export TMPDIR=/scr/<username>/tmp` or `export HF_HOME=/scr/<username>/hf`.
- **`/data` is not a backup either.** It survives the failure of one disk, but not an accidental `rm`. Keep code in GitHub and anything irreplaceable somewhere else as well.
- Your home directory is private by default. To share a directory with the lab, give it to the lab group: `chgrp -R climate-analytics-lab <dir> && chmod -R g+rX <dir>`.

### **Sharing the GPUs**

The eight GPUs are shared between two labs and nothing stops two jobs landing on the same card, so it only works if everyone looks before they launch.

1. **Check what is free before you start.** `gpustat` shows the memory in use on each GPU and who is using it; `nvidia-smi` lists every process; `nvtop` gives a live view.
2. **Pick a free GPU and pin your job to it:**

   `CUDA_VISIBLE_DEVICES=3 python train.py`

   Without this, most libraries start on GPU 0, and some reserve memory on *every* GPU. In a notebook, set it in the first cell, before importing the library: `import os; os.environ["CUDA_VISIBLE_DEVICES"] = "3"`.
3. **Do not leave Jupyter kernels open that are using a GPU.** A kernel keeps its GPU memory for as long as it is running, even when no cell is executing, and some libraries reserve most of the card as soon as they are imported. An idle notebook can therefore block a whole GPU for everyone else. Shut the kernel down (Kernel > Shut Down Kernel, or stop the Jupyter server) when you finish, then check with `gpustat` or `nvidia-smi` that your processes have gone. If one is left behind, `kill <PID>` using the PID that `nvidia-smi` shows.
4. **Only reserve the memory you need.**
   - JAX reserves 75% of each visible GPU at start-up. Set `XLA_PYTHON_CLIENT_PREALLOCATE=false` to allocate on demand, or `XLA_PYTHON_CLIENT_MEM_FRACTION=0.3` to cap it.
   - TensorFlow reserves all the memory of every visible GPU. Set `TF_FORCE_GPU_ALLOW_GROWTH=true`.
   - PyTorch allocates on demand, but keeps what it has allocated until the process exits.
5. **Take one GPU by default.** If you need several, or one for more than a few days, let the group know first. Large sweeps and long training runs belong on [Nautilus](https://github.com/climate-analytics-lab/CAL-Wiki/wiki/Guide-to-UCSD-Nautilus).
6. **Do not join a card that is already busy** without asking its owner: two jobs on one GPU both slow down, and the second can crash the first by running it out of memory.
7. **CPUs and memory are shared too.** Limit data-loader workers and threads to what you need (e.g. `num_workers=8`, `OMP_NUM_THREADS=8`) rather than using every core.
8. Run long jobs inside `tmux` or `screen` (see [Using Screen](#using-screen)) so they survive a dropped connection, and check on them now and then so a finished or crashed job is not left holding a GPU.


## **Nautilus shared computing cluster** [preferred for ML jobs]

[https://portal.nrp-nautilus.io/](https://portal.nrp-nautilus.io/)

Namespace: climate-analytics

See [UCSD Nautilus guide](https://github.com/climate-analytics-lab/CAL-Wiki/wiki/Guide-to-UCSD-Nautilus). 

**WARNING**, do not use ‘sleep’ in your pods to keep them alive \- you will be banned (permanently)\! Use existing JupyterHub services for running Jupyter.


# **Training guides**

* Github: [https://foundations.projectpythia.org/foundations/getting-started-github.html](https://foundations.projectpythia.org/foundations/getting-started-github.html)  
* The Software Carpentry organisation have some great introductory Python lessons: [https://software-carpentry.org/lessons/](https://software-carpentry.org/lessons/)


## **Using jupyter on remote machines**

### **Login to machine using port forwarding**

You choose the port number – just make sure it’s the same throughout. The port number should be larger than 1024 and smaller than 64000, otherwise you’ll get errors.

 - if using on more than one machine (cosmogramma and SDSC) make sure the port number is unique!

`ssh <username>@<server> -XY -A -L <port>:localhost:<port>`

If necessary, you can tunnel through a login machine to get access:

`‘ssh -A -XY username@jasmin-login1.ceda.ac.uk -L <port>:localhost:<port> -t ' ssh <username>@<analysis_server>.ceda.ac.uk -XY -L <port>:localhost:<port>’ ‘`


### **Install the necessary conda packages**

If not yet installed, download and install miniconda:

* Download the bash installation package:

`wget [https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86\_64.sh](https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86.sh)  `
	

* Install the package: bash Miniconda3-latest-Linux-x86\_64.sh  
  * When it says run conda init say yes \- this will set up a path for conda in your bashrc file

Then use  ‘conda install’ to install the modules/packages that you need, e.g.:

* numpy / xarray / netCDF4 / matplotlib   
* Jupyterlab  
* nb\_conda\_kernels

`conda install -c conda-forge xarray netcdf4 jupyterlab ipykernel nb_conda_kernels`

`conda create -n <env_name> -c conda-forge …`

### **Run Jupyterlab**

Set password for jupyter with:

`jupyter notebook password`

 Run Jupyterlab:

`jupyter lab --no-browser --port=xxxxx`

Just copy and paste the http link the terminal gives you or .. 

Open in browser:

http://localhost:xxxxx/lab

.. and enter password (if you did that step) or token shown on terminal

### **A few additional helpful things for Jupyter notebooks in general:**

#### **Using Screen**

In the terminal, if you type screen it will open a new ‘tab’ that stays open and running when you log off the server/computer/turn off your computer.

If you then type (in the screen):

`jupyter notebook --no-browser --port=xxxx`

It will keep the notebook open when you log off.

Useful screen things:

* When you’re in the screen you can detach from it (but keep it running) but pressing ctr+a+d  
* You can completely close (or kill) the screen by pressing ctr+a+k, then pressing y  
* Once you’ve detached from the screen you can reattach by typing screen \-r (if you have more than one screen open this will give you a list of screens, then just type in the screen \-r id, e.g. screen \-r 8631.pts-6.cumulus)

#### **Install conda packages to the environments from within a notebook:**

` ! conda install -c conda-forge --yes …`

#### **Set width of cells to the entire browser window:**

```python
from IPython.core.display import display, HTML

display(HTML("\<style\>.container { width:100% \!important; }\</style\>"))
```

#### **Set inline figure format to svg (vector graphics, thus zoomable without blurring)**

`%config InlineBackend.figure\_format \= 'svg'`

# **Useful Python packages**

## **Climate data**

* **xarray** \- Powerful pandas like interface to multi-dimensional datasets that can do out-of-memory and parallel computations easily.

## **Plotting**

* **Seaborn \-** makes pretty plots

## **Machine learning**

* **scikit-learn \-** Useful machine learning package for off-the-shelf implementations

## **Miscellaneous**

* **metpy** \- Useful meteorological functions (e.g. CAPE and potential temperature) and data reading routines  
* **geopandas \-** Useful for dealing with geometric areas, shapefiles and other GIS data