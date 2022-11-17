This is a general protocol for working with 16S metagenomics data with QIIME2 and is largely based off the [QIIME2 "Moving Pictures" tutorials](https://docs.qiime2.org/2022.8/tutorials/moving-pictures/) and the [Langille Lab's Amplicon SOP](https://github.com/LangilleLab/microbiome_helper/wiki/Amplicon-SOP-v2-(qiime2-2022.2)).

This is largely meant for a quick pipeline that produces some usable data ([Figure 1](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#figure-1-pipeline-overview-for-this-general-protocol)). For more detailed rationale and usage of the following plugins, go to the official QIIME2 docs.

Please note: this script is a constant work-in-progress and may be updated without official notice. Take a look at the revisions to see the editing history.

## Table of Contents
* [Requirements](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#requirements)
* [Prelude](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#prelude)
  * [QIIME2 Artifacts](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#qiime-2-artifacts)
  * [Filename Conventions](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#filename-conventions)
  * [Metadata](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#metadata)
  * [Jobs in Parallel](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#jobs-in-parallel)
  * [I/O Variables](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#io-variables)
  * [Activate the Conda Environment](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#activate-the-conda-environment)
* [1. Import and Demultiplex](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#1-import-and-demultiplex)
  * [1.1 Import as Casava 1.8 paired-end](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#11-import-as-casava-18-paired-end)
  * [1.2 Trim (phased/pooled/multiplexed) primers with cutadapt](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#12-trim-phasedpooledmultiplexed-primers-with-cutadapt)
  * [1.3 Visualize Trimming and Quality Scores](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#13-visualize-trimming-and-quality-scores)
* [2A. Filter and Denoise with denoise-16S](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#2a-filter-and-denoise-with-denoise-16s)
  * [2A.1 Joining Paired End Reads](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#2a1-joining-paired-end-reads)
  * [2A.2 Quality Score Filtering](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#2a2-quality-score-filtering)
  * [2A.3 Deblur Denoising](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#2a3-deblur-denoising)
* [2B. Filter and Denoise with DADA2](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#2b-filter-and-denoise-with-dada2)
  * [2B.1 DADA2 denoising](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#2b1-dada2-denoising)
* [3. Open-Reference OTU Clustering](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#3-open-reference-otu-clustering)
  * [3.1 Open-reference OTU Clustering with vsearch](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#31-open-reference-otu-clustering-with-vsearch)
* [4. Chimera Filtering and Abundance Filtering](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#4-chimera-filtering-and-abundance-filtering)
  * [4.1 De novo Chimera Filtering with uchime](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#41-de-novo-chimera-filtering-with-uchime)
  * [4.2 Filtering the Feature Tables and Sequences to Non-chimeric Sequences](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#42-filtering-the-feature-tables-and-sequences-to-non-chimeric-sequences)
* [5. Taxonomic Classification](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#5-taxonomic-classification)
  * [5.1 Feature classifying with trained Naive Bayes classifier and sklearn](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#51-feature-classifying-with-trained-naive-bayes-classifier-and-sklearn)
* [6. Plotting Taxonomic Composition](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#6-plotting-taxonomic-composition)
* [7. Phylogenetic Tree](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#7-phylogenetic-tree)
* [8. Alpha and Beta Diversity](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#8-alpha-and-beta-diversity)
  * [8. 1Alpha Diversity](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#81-alpha-diversity)
  * [8.2 Beta Diversity](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#82-beta-diversity)
* [9. ANCOM](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#9-ancom)
* [FAQ](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#faq)

![qiime-analysis](https://user-images.githubusercontent.com/90236200/202530145-acc06bbb-ea2f-4dca-9ec1-7fe5087ed8db.png)

#### **Figure 1.** Pipeline overview for this general protocol.

## Requirements
This protocol is written to be used with QIIME2 (v2022.8). Although the protocol will likely still work with future versions, please keep in mind that the commands and behaviours may have slightly changed.

## Prelude

### QIIME 2 Artifacts
As you continue through the protocol, you may notice that QIIME2 files have special file extensions. The `.qza` extension denotes a QIIME2 artifact (which is essentially a disguised `.zip` file). These files are the inputs and outputs of QIIME2 plugins and is usefully contained to keep track of provenance. To access the contents of these files, use the `qiime tools` plugins ([official QIIME2 documentation](https://docs.qiime2.org/2022.8/tutorials/utilities/)). The `.qzv` extension denotes a QIIME2 visualization. These can be visualized with [QIIME2's web viewer](https://view.qiime2.org/), or natively via the command `qiime tools view` (note that this requires a display and will likely not be possible with your conda environment in WSL2.

### Filename Conventions
For convenience, this protocol assumes that files are named in Casava 1.8 format -- this should also be the default file format when files are taken directly from the MiSeq. For sanity, check that the files follow the following:

`{sample-name}_S{identifier}_L{lane-number}_R{read-number}_{set-number}.fastq.gz`

Each of the fields, in order:
1. **sample-name**: this is the name of the sample. Make sure that the sample name does not contain underscores.
1. **identifier**: this will be some number, not super important but the format does check that it's there.
1. **lane-number**: again, probably just some number, but the formatting here is important.
1. **read-number**: depending on whether this is paired-end or single-end, you should be expecting a 1 or 2 in your set of files. If this came off the Illumina MiSeq, this is probably paired-end -- look for a pair of files with R1 and R2 in this position. 
1. **set-number**: probably not an important number; still make sure that it's there.

If the files are not in Casava 1.8 format, it is also possible to generate a manifest file for importing. See the following scripts for more information: 

* [generate_qiime2_manifest.py](https://github.com/KPU-AGC/metagenomics/blob/main/helper-scripts/generate_qiime2_manifest.py) to generate a manifest file
* [ion_fmt_to_casava.py](https://github.com/KPU-AGC/metagenomics/blob/main/iontorrent-helper-scripts/ion_fmt_to_casava.py) to simply rename everything to casava format

### Metadata
The QIIME2 metadata file will set up the foundation for downstream analysis. Before proceeding, make sure that this file is set up properly. QIIME2 metadata files are tab-delimited files. For more information, please see the official documentation for [metadata in QIIME 2](https://docs.qiime2.org/2022.8/tutorials/metadata/). To make this process slightly easier, there is a script that can generate a `metadata.tab` file from a given directory of `.fastq.gz` files ([generate_qiime2_metadata.py](https://github.com/KPU-AGC/metagenomics/blob/main/helper-scripts/generate_qiime2_metadata.py)).

In the pipeline scripts, make sure to set the path of your metadata file.

```
METADATA="metadata.tab"
```

### Jobs in Parallel
Some QIIME2 plugins can be run in parallel to better distribute processing. This is generally more computationally efficient but be careful with how many cores you decide to allot for the pipeline. Set this to 1 if you are unsure.

```
NCORES=4
```

### I/O Variables
To make things slightly easier, especially for testing different plugins, variables can be set for the input and output directories.

```
INPUT_DIR="raw-data"
OUTPUT_DIR="output"
```

### Activate the Conda Environment
Not having the correct conda environment active is a very common and easy source of error. If the conda environment is not active, all commands will fail as QIIME2 is not recognized as installed. If QIIME2 was installed using the tutorial in OneNote, or the [official QIIME2 docs](https://docs.qiime2.org/2022.8/install/), use the following command to activate the conda environment:

```
conda activate qiime2-2022.8
```

## 1. Import and Demultiplex
### 1.1 Import as Casava 1.8 paired-end
As previously mentioned, this pipeline is somewhat more streamlined with Casava 1.8 filenames. The following command will import the raw paired-end `.fastq.gz` data as a QIIME2 artifact. For reference to pipeline diagram above, the resulting format is `SampleData[PairedEndSequencesWithQuality]`. As the format name suggests, the input sequences in this data type are paired and contain quality information which can be used for filtering downstream. 

```
qiime tools import \
    --type SampleData[PairedEndSequencesWithQuality] \
    --input-path $INPUT_DIR \
    --output-path $OUTPUT_DIR/reads.qza \
    --input-format CasavaOneEightSingleLanePerSampleDirFmt
```

### 1.2 Trim (phased/pooled/multiplexed) primers with cutadapt
The following command will extract fastq sequences that contain the primers and will trim away everything preceding and including the primer. In the case of multiplexed or pooled primers, this is useful in isolating regions of interest and trimming for downstream analysis. In the case of phased primers, this deals with the potentially computationally difficult task of demultiplexing and trimming primers of variable length and sequence. 
```
qiime cutadapt trim-paired \
    --i-demultiplexed-sequences $OUTPUT_DIR/reads.qza \
    --p-anywhere-f CCTACGGGNGGCWGCAG \
    --p-anywhere-r GACTACHVGGGTATCTAATCC \
    --p-discard-untrimmed \
    --p-no-indels \
    --p-cores $NCORES \
    --o-trimmed-sequences $OUTPUT_DIR/reads_trimmed.qza
```

* `--p-discard-untrimmed` specifies that sequences that do not contain the primer will be discarded.
* `--p-no-indels` specifies that no insertions nor deletions are considered when scanning for the primer sequence.

#### Alternative primers
```
Primer set            Forward (5'-3')            Reverse (5'-3')
V1V2                  AGRGTTTGATYMTGGCTC         CTGCTGCCTYCCGTA
V2V3                  GGCGNACGGGTGAGTAA          WTTACCGCGGCTGCTGG
V3V4                  CCTACGGGNGGCWGCAG          GACTACHVGGGTATCTAATCC
V4V5                  GTGYCAGCMGCCGCGGTAA        CCGYCAATTYMTTTRAGTTT
V5V7                  GGATTAGATACCCBRGTAGTC      ACGTCRTCCCCDCCTTCCTC
V7V9                  YAACGAGCGMRACCC            TACGGYTACCTTGTTAYGACTT
ITS1                  CTTGGTCATTTAGAGGAAGTAA     GCTGCGTTCTTCATCGATGC
```
### 1.3 Visualize Trimming and Quality Scores
At this point it's good practice to visualize the results of the trimming. Again, these can be viewed using [QIIME2's web viewer](https://view.qiime2.org/), or natively via the command `qiime tools view`.

```
qiime demux summarize \
    --i-data $OUTPUT_DIR/reads_trimmed.qza \
    --o-visualization $OUTPUT_DIR/reads_trimmed_summary.qzv
```


## 2A. Filter and Denoise with denoise-16S

### 2A.1 Joining Paired End Reads
Prior to denoising (which is the next step), the paired reads must be joined with the following command:
```
qiime vsearch join-pairs \
    --i-demultiplexed-seqs $OUTPUT_DIR/reads_trimmed.qza \
    --o-joined-sequences $OUTPUT_DIR/reads_trimmed_joined.qza
```

### 2A.2 Quality Score Filtering

```
qiime quality-filter q-score \
    --i-demux $OUTPUT_DIR/reads_trimmed_joined.qza \
    --o-filter-stats $OUTPUT_DIR/filt_stats.qza \
    --o-filtered-sequences $OUTPUT_DIR/reads_trimmed_joined_filt.qza
```

### 2A.3 Deblur Denoising

```
qiime deblur denoise-16S \
    --i-demultiplexed-seqs $OUTPUT_DIR/reads_trimmed_joined_filt.qza \
    --p-trim-length 270 \
    --p-sample-stats \
    --p-min-reads 1 \
    --p-jobs-to-start $NCORES \
    --output-dir $OUTPUT_DIR/deblur-output
```

## 2B. Filter and Denoise with DADA2

### 2B.1 DADA2 Denoising

```
qiime deblur denoise-16S \
    --i-demultiplexed-seqs $OUTPUT_DIR/reads_trimmed_joined_filt.qza \
    --p-trim-length 270 \
    --p-sample-stats \
    --p-min-reads 1 \
    --p-jobs-to-start $NCORES \
    --output-dir $OUTPUT_DIR/deblur-output
```

## 3. OTU Clustering

### 3.1 Open-reference OTU Clustering with vsearch 

```
qiime vsearch cluster-features-open-reference \
    --i-sequences $OUTPUT_DIR/deblur-output/representative_sequences.qza \
    --i-table $OUTPUT_DIR/deblur-output/table.qza \
    --i-reference-sequences $REFERENCE_SEQUENCES \
    --p-perc-identity 0.97 \
    --p-threads $NCORES \
    --output-dir $OUTPUT_DIR/cluster-output
```

## 4. Chimera Filtering and Abundance Filtering

### 4.1 _De novo_ Chimera Filtering with uchime

```
qiime vsearch uchime-denovo \
    --i-table $OUTPUT_DIR/cluster-output/clustered_table.qza \
    --i-sequences $OUTPUT_DIR/cluster-output/clustered_sequences.qza \
    --output-dir $OUTPUT_DIR/chimera-filter-output
```

### 4.2 Filtering the Feature Tables and Sequences to Non-chimeric Sequences

```
qiime feature-table filter-features \
    --i-table $OUTPUT_DIR/cluster-output/clustered_table.qza \
    --m-metadata-file $OUTPUT_DIR/chimera-filter-output/nonchimeras.qza \
    --o-filtered-table $OUTPUT_DIR/cluster-output/clustered_table_nonchimeric.qza
qiime feature-table filter-seqs \
    --i-data $OUTPUT_DIR/cluster-output/clustered_sequences.qza \
    --m-metadata-file $OUTPUT_DIR/chimera-filter-output/nonchimeras.qza \
    --o-filtered-data $OUTPUT_DIR/cluster-output/clustered_sequences_nonchimeric.qza
```

## 5. Taxonomic Classification

### 5.1 Feature classifying with trained Naive Bayes classifier and sklearn

```
qiime feature-classifier classify-sklearn \
    --i-reads $OUTPUT_DIR/cluster-output/clustered_sequences_nonchimeric.qza \
    --i-classifier $CLASSIFIER \
    --p-n-jobs $NCORES \
    --output-dir $OUTPUT_DIR/taxa
```

## 6. Plotting Taxonomic Composition

```
qiime taxa barplot \
    --i-table $OUTPUT_DIR/cluster-output/clustered_table_nonchimeric_decontam.qza \
    --i-taxonomy $OUTPUT_DIR/taxa/classification.qza \
    --m-metadata-file $METADATA \
    --o-visualization $OUTPUT_DIR/taxa/taxa_barplot.qzv
```

## 7. Phylogenetic Tree

```
qiime phylogeny align-to-tree-mafft-fasttree \
    --i-sequences $OUTPUT_DIR/cluster-output/clustered_sequences_nonchimeric.qza \
    --p-n-threads $NCORES \
    --output-dir $OUTPUT_DIR/tree
```

## 8. Alpha and Beta Diversity

### 8.1 Alpha Diversity

### 8.2 Beta Diversity

## 9. ANCOM

## FAQ