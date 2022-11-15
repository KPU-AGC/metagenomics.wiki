This is a general protocol for working with 16S metagenomics data with QIIME2 and is largely based off the [QIIME2 "Moving Pictures" tutorials](https://docs.qiime2.org/2022.8/tutorials/moving-pictures/). This is largely meant for a quick pipeline that produces some usable data ([Figure 1](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1-(qiime2-2022.8)#figure-1-pipeline-overview-for-this-general-protocol)). For more detailed rationale and usage of the following plugins, go to the official QIIME2 docs.

Please note: this script is a constant work-in-progress and may be updated without official notice. Take a look at the revisions to see the editing history.

![qiime-analysis](https://user-images.githubusercontent.com/90236200/201806503-10320d5f-1679-4fa0-bafc-9f07d542002b.png)
#### **Figure 1.** Pipeline overview for this general protocol.



## Table of Contents
* [Requirements](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1-(qiime2-2022.8)#requirements)
  * [Filename Conventions](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1-(qiime2-2022.8)#filename-conventions)
  * [Metadata](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1-(qiime2-2022.8)#metadata)
* [Prelude](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1-(qiime2-2022.8)#prelude)

## Requirements
This protocol is written with QIIME2 (v2022.8) in mind. Although the protocol will likely still work with future versions, the commands and behaviours may have slightly changed. Keep this in mind.

## Prelude

### Filename Conventions
asdfasdfasdf

### Metadata
You probably want to set up the metadata file which will be the basis of most downstream analysis.

## 1. Import and Demultiplex
### 1.1 File Formatting