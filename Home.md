Welcome to the YAATAP wiki!

# Our team

 * Felipe Vaz Peres
 * Jorge Mario Munoz Pérez
 * Renato Augusto Corrêa dos Santos
 * Dr. rer. nat. Diego Mauricio Riaño Pachón

# About our pipeline

# Setup

We followed steps described in the [SnakeMake SETUP page](https://snakemake.readthedocs.io/en/stable/tutorial/setup.html). Briefly, we created a conda environment and installed the Mambaforge Conda based distribution.

```bash
module load miniconda3
conda create -n snakemake_racs
conda install -n snakemake_racs -c conda-forge mamba
```

Next, we installed Snakemake with `mamba` in the activated environment ("snakemake_racs" in this example):

```bash
conda activate snakemake_racs
mamba install -c conda-forge -c bioconda snakemake
```