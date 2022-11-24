# Advanced Resource Computing (ARC) Best Practices

## ARC Wiki resource:

Wiki page:[https://rcs.ucalgary.ca/ARC_Cluster_Guide ](https://rcs.ucalgary.ca/ARC_Cluster_Guide )

**Notes: The wiki page has not been updated in  awhile and is used as supplementary material for the construction of this document. The following ARC best practices document is used as a resource to navigate the slurm HPC scheduler on ARC.**

***

<br>
<br>

## Login node

The login node can be used for **short tasks** such as copying, editing, or moving files, compiling programs and running short tests for developing programs. It is suggested that CPU intensive workloads are restricted to 15 minutes per ARC guidelines. For workloads greater than 15 minutes [our cluster guidelines](https://rcs.ucalgary.ca/General_Cluster_Guidelines_and_Policies), please request an interactive node using 
[salloc command](https://rcs.ucalgary.ca/Running_jobs#Interactive_jobs)

<br>
<br>

## Commands to find out ARC resources

Commands to list some useful information of ARC resources.

### `arc.hardware`

This commands lists all available partitions, number of nodes per partition, number of cpus per node, amount of memory per node in MB, and GPUs per node

output:

Node specifications per partition:


| Partition|   Node count |   CPUs /node |   Memory (MB) |     GPUs/node [ Node list]|
| :---      |    :----  |   :--- | :---   |    :----  |
|   bigmem |      2 |     80 |  3000000 |  fm[1-2] |
| |1     | 40  | 4 127000   |   a100:4  mmg1 |
|| 1   |   40  | 8256000  |    a100:2 mmg2|
|  cpu2013 |     14   |   16  |  120000      |        h[1-14]
| cpu2017-bf05 |     16    |  28  |  245000       |       s[1-16]
| |     20   |   28 |   188000          |    th[1-20]
| cpu2019 |     40   |   40  |  185000   |           fc[22-61]
|cpu2019-bf05 |     87  |    40   | 185000     |         fc[1-21,62-127]
| cpu2021 |     17    |  48   | 185000    |          mc[1-11,14-19]
| cpu2021-bf24 |     21 |      48  |  185000     |         mc[23-43]
|   |      7    |  48  |  381000        |      mc[49-55]
| cpu2022 |     52   |   52  |  256000          |    mc[73-124]
|cpu2022-bf24 |     16   |   52   | 256000   |          mc[57-72]
|    gpu-a100 |      6    |  40  |  515000   |   a100:2  mg[1-6]
|   gpu-v100 |     13   |   40  |  753000     | v100:2  fg[1-13]
|    lattice |    196   |    8  |   11800    |          cn[169-364]
|   parallel |    572  |    12    | 23000     |         cn[0513-0544,0557-1096]
|            |      4   |   12  |   23000   |  m2070:2  cn[0553-0556]
|     single |    168     |  8 |    11800    |          cn[001-168]
|    synergy |     16  |    28  |  245000   |           s[1-16]


### `arc.limits`

This command is useful for figuring out the Max Wall time (MaxWall) for each partition.



### `arc.jobs`

 This command displays the number of jobs running on each partition.


### `arc.nodes`

This command lists the number of nodes allocated for each partition. 


***


## Job execution guidelines

## Interactive jobs

To avoid arc login node from being over loaded, any CPU intensive jobs must be either submitted tot he cluster or an interactive node should be requested. Please request an interactive node using 
[salloc command](https://rcs.ucalgary.ca/Running_jobs#Interactive_jobs)

An few examples of salloc command are as follows:


`salloc --time 5:00:00  -n 8 `

`salloc --time 5:00:00 --partition cpu2019 -n 8 --mem 38G`

`salloc --time 5:00:00 --partition cpu2017-bf05,cpu2019-bf05,cpu2021-bf24,cpu2019,cpu2021,cpu2022,cpu2013,bigmem,synergy -n 14 --mem 60G`


_Parameters:_

**--time** – The amount of time to allocate for the salloc command. Maximum is 5 hours (i.e. 5:00:00)

**--partition** – The slurm partitions to allocate for the salloc command provided as a list delimited by commas “,”.

**-n** threads

**--mem ** – The memory in RAM to allocate for the salloc command.


## Job submission

Running a slurm job script file.
sbatch < slurm_batch_file.sh

## Batch jobs

Job arrays

Job array submission header:

#SBATCH --ntasks=1
#SBATCH --cpus-per-task=14
#SBATCH --time=1-00:00:00
#SBATCH --mem=60G
#SBATCH --array=1-6%6
#SBATCH --output=ecami_pangenomes_job_array.%A_%a.out
#SBATCH --error=ecami_pangenomes_job_array.%A_%a.err



Slurm job script header options

#SBATCH --ntasks - are how many processes you want to use for parallel tasks.

#SBATCH --ntasks=1 

Good for one node on a partition. (i.e. running a program using 14 cpu threads)

Use for interactive jobs, batch jobs, job arrays.  using a single node.

#SBATCH --ntasks=N

N >=2  

Good for parallel processing like mpi programming. 

https://stackoverflow.com/questions/39186698/what-does-the-ntasks-or-n-tasks-does-in-slurm


#SBATCH --cpus-per-task=14

#SBATCH --time=1-00:00:00

#SBATCH --mem=60G

#SBATCH --array=1-6%6

#SBATCH --output=ecami_pangenomes_job_array.%A_%a.out
#SBATCH --error=ecami_pangenomes_job_array.%A_%a.err



Useful slurm commands;

1.	sbatch – Used for submitting the slurm scripts.
2.	squeue - . 
3.	salloc - .
4.	
5.	sinfo –
6.	
7.	seff - . 

Slurm documentation manual website.
https://slurm.schedmd.com/documentation.html

Useful website resources.

1.	https://slurm.schedmd.com/tutorials.html

2.	https://slurm.schedmd.com/pdfs/summary.pdf

3.	This is a good vim text editor hotkey shortcut blog. Will help with speeding up text file navigation when constructing slurm job scripts. https://scaron.info/blog/vim-keyboard-shortcuts.html

Useful examples:

singularity run -H $HOME -B /work:/work -B /bulk:/bulk /global/software/singularity/images/software/alphafold_2.0.0.sif --fasta_paths /work/sycuro_lab/kevin/dominant_lactobacillus_genomes/L_iners_pullulanase_blastn/lactobacillus_iners_GCF_000179995.1_LEAF_3008A-a_pula.fasta --output_dir /work/sycuro_lab/kevin/dominant_lactobacillus_genomes/alphafold_results

`(base) [kevin.muirhead@arc Cpn60]$ sbatch_id=$(sbatch < bbmap_cpn60_db_pct100.sh)`
`(base) [kevin.muirhead@arc Cpn60]$ echo $sbatch_id`
Submitted batch job 16568241


## Good practices for project setup

1. Use consistent naming convention.
2. Use consistent directory names for projects
3. For shared projects, make sure all directories and files have correct permissions for the group to read write and execute.













































































































































































































































































