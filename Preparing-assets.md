precisionFDA documentation on assets: https://precision.fda.gov/docs/creating_apps#dev-assets 

Assets are tarballs (file archives) that contain anything you want to supply to Apps (e.g. executables, R packages, scripts, data files).

Since Apps unpack assets at the root, a key concept for preparing files for assets is that you need to create a `fake-root` directory and pay attention to the paths in which you place files. For example, if you install software on a workstation in `/opt/myprogram`, you should emulate that within the `fake-root` and copy all files under `/opt/myprogram` to `fake-root/opt/myprogram`. 

## Installing software <a name = "install"></a> 

This example will walk through two ways to install the method `PurBayes`. 

1. Install the dependency `JAGS` and install `PurBayes` from CRAN
2. Install `PurBayes` via conda 

The first method will include downloading a preinstalled Ubuntu pacakge ([2a](#ubuntu)) and an R package ([2b](#r)). The second method will include installing miniconda and setting up a conda environment ([2c](#conda)). 

### 2a. Ubuntu packages <a name = "ubuntu"></a> 

There are several packages for Ubuntu that are available in the Ubuntu Pacakge archive. You can search for available packages on https://packages.ubuntu.com/. 

One of the pre-requisites for installing `PurBayes` is the software [JAGS](https://mcmc-jags.sourceforge.io/), which is a program for analysis of Bayesian hierarchical models using Markov Chain Monte Carlo simulation. 

Since this program is available in the Ubuntu Package Archive, we can install it on a Workstation by running the command `sudo apt-get install jags`. 

[[https://github.com/llyzhng/pfda-tutorials/blob/main/images/sudo-apt-get-install-jags.png]]

Note, when creating an App on precisionFDA, if the App requires the `JAGS` package, you must add it to the VM environment. From the Create App page, you can add Ubuntu Packages by typing the package name in the and hitting the plus icon. 

[[https://github.com/llyzhng/pfda-tutorials/blob/main/images/jags-1.png]]

The added packages can then be seen underneath. 

[[https://github.com/llyzhng/pfda-tutorials/blob/main/images/jags-2.png]]

### 2b. R packages <a name = "r"></a> 

`PurBayes` is available as an R package on CRAN. `R` is preinstalled on Ubuntu, so on the workstation, you can just run `R` from the command-line to start it.

Next, run the command `install.packages("PurBayes")` and select a CRAN mirror to install. This will install the dependencies `coda` and `rjags` along with `PurBayes`.


[[https://github.com/llyzhng/pfda-tutorials/blob/main/images/cran-purbayes-1.png]]


Note, here R is installing the packages to the default library `/usr/local/lib/R/site-library`. 

Exiting out of R using `q()`, we can then list the packages installed to check. 

[[https://github.com/llyzhng/pfda-tutorials/blob/main/images/r-packages-lib.png]]

The next step is to setup the asset for upload. Copy the library to a fake root directory: 

```
mkdir -p fake-root/usr/local/lib/R
cp -r /usr/local/lib/R/site-library fake-root/usr/local/lib/R
```

And create a readme file describing the asset. For example `purbayes-readme.txt`:

```
This asset contains the R package `PurBayes` and its dependencies `coda` and `rjags`.

Note: to use this asset, you must supply the Ubuntu package `jags` to the VM environment
```

For instructions on uploading to precisionFDA, see section 3. [Uploading the asset to precisionFDA](#pfda). 

### 2c. Conda environments <a name = "conda"></a> 

Conda is a package and environment management system that makes installing software and dependencies easy and convenient. Many bioinformatics tools and other software are available through Conda through the `bioconda` or `conda-forge` channels. This tutorial will not cover Conda in depth, so consult the user guide: https://docs.conda.io/projects/conda/en/latest/user-guide/index.html. 

This section will go through installing Miniconda and setting up a conda environment containing `PurBayes`.

### Installing Miniconda 

First, from a Workstation, we download and install Miniconda: 

```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```

Follow the installation prompts to install. After scrolling through the license terms, you will need to enter `yes`. The default install location is `/home/dnanexus/miniconda3`. The next prompt asks whether you wish to initialize Miniconda3 by running conda init. Enter `yes`. 

Then, run `source /home/dnanexus/.bashrc` to activate conda. You should see `(base)` appear in the terminal, which means the base conda environment is active. 

[[https://github.com/llyzhng/pfda-tutorials/blob/main/images/conda-base.png]]

### Creating a conda environment

We can create a new environment with the command `conda create`. Here we name the environment `purbayes`. 

```
conda create -n purbayes 
```

Next, activate the environment and use conda to install `PurBayes`. The `PurBayes` R package happens to be available on conda: https://anaconda.org/conda-forge/r-purbayes. 

```
conda activate purbayes
conda install -c conda-forge r-purbayes
```

Conda will install all necessary dependencies. You can check that `PurBayes` is installed by loading the package in R:

[[https://github.com/llyzhng/pfda-tutorials/blob/main/images/conda-check-r.png]]

### Preparing the conda environment for upload 

The next step is to setup the asset for upload. Since conda is installed to `/home/dnanexus/miniconda3`, we want to emulate this structure in a fake root directory: 

```
mkdir -p fake-root/home/dnanexus
mv miniconda3 fake-root/home/dnanexus
```

And create a readme file describing the asset. 


 > **Note:** When creating an app using an asset containing a conda environment, you need to initialize conda, store the current python path, and then unset the python path to be able to activate conda environments. For example, at the beginning of the shell script of your new app: 
>
> ```
> . /home/dnanexus/miniconda3/etc/profile.d/conda.sh
> oldpythonpath=$PYTHONPATH
> unset PYTHONPATH
> conda activate purbayes
> ```
>
> Also, you need to deactivate the conda environment and reset the original python path before emitting output files. 
>
> ```
> conda deactivate
> export PYTHONPATH=$oldpythonpath
> emit outfile example-output.txt
> ```