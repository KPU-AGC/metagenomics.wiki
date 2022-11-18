## Introduction

QIIME2 (read: chime-two) is a valuable open-source pipeline for microbiome analysis. [Read the official ComputeCanada documentation on QIIME2 here.](https://docs.alliancecan.ca/wiki/QIIME) Unfortunately, there are issues related to QIIME2 installations with Anaconda/Miniconda on ComputeCanada. As a result, its usage is somewhat more involved.

## Table of Contents
* [Installation directly on ComputeCanada](https://github.com/KPU-AGC/metagenomics/wiki/Installing-QIIME2-(Singularity-ComputeCanada)#installation-directly-on-computecanada)
* [Usage](https://github.com/KPU-AGC/metagenomics/wiki/Installing-QIIME2-(Singularity-ComputeCanada)#usage)
* [FAQ/Common Errors](https://github.com/KPU-AGC/metagenomics/wiki/Installing-QIIME2-(Singularity-ComputeCanada)#faqcommon-errors)

## Installation directly on ComputeCanada
**Note**: This step should not be required as of 2022-08-29.
As noted in the title, this should not be required on ComputeCanada as there should already be an installation of QIIME2 in the AGC directory. However, the protocol for such will be listed here for posterity. Note that it is not specifically required that the singularity image be built on ComputeCanada. It is also possible to transfer a singularity image from a personal computer. 

Installation is dependent on which cluster is being used. The Applied Genomics Centre tends to use the Cedar cluster and so the following instructions will proceed with a Cedar installation. 

**1. Navigate to the scratch directory and start an interactive job.**
```
[name@server ~]$ cd ~/scratch 
[name@server ~]$ salloc --mem-per-cpu=2000 --cpus-per-task=4 --time=1:0:0 
```

**2. On the compute node that has been allocated, load the Singularity module and build your image.**
Note that qiime2-2022.2 has been selected below. Navigate to quay.io/qiime2 to select the version that is needed.
```
[name@server ~]$ module load singularity 
[name@server ~]$ singularity build qiime2-2022.2.sif docker://quay.io/qiime2/core:2022.2 
```

**3. Test the installation of QIIME2. If correctly installed, this should produce a list of commands. **
```
[name@server ~]$ singularity exec qiime2-2022.2.sif qiime 
```


## Usage
After installation is complete, all commands must be run using Singularity. 

```
[name@server ~] $ module load singularity
[name@server ~] $ singularity exec qiime2-2022.2.sif <your QIIME command> 
```

Note that for input and output, paths must be bound in singularity to be usable. As the number of required flags and commands increases greatly with QIIME2's implementation in singularity, it is recommended that the continuation character -- `\` (backslash) -- be used to maintain readability.
```
singularity exec \ 
    qiime2-2022.2.sif \ 
    -B absolute/path/to/input:/inputs \ 
    -B absolute/path/to/output:/outputs \
    <your QIIME command> 
```


## FAQ/Common Errors
* **file not found**: This is most likely due to errors in binding via singularity. Make sure that the pathing is properly resolved.  
