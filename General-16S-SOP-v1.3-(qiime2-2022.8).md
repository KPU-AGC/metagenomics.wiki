This is a general protocol for working with 16S metagenomics data with QIIME2 and is largely based off the [QIIME2 "Moving Pictures" tutorials](https://docs.qiime2.org/2022.8/tutorials/moving-pictures/) and the [Langille Lab's Amplicon SOP](https://github.com/LangilleLab/microbiome_helper/wiki/Amplicon-SOP-v2-(qiime2-2022.2)).

This protocol is meant as a quick pipeline that produces some usable data ([Figure 1](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#figure-1-pipeline-overview-for-this-general-protocol)). For more detailed rationale and usage of the following plugins, go to the [official QIIME2 docs](https://docs.qiime2.org/2022.8/).

Please note: this script is a constant work-in-progress and may be updated without official notice. The script in its entirety should be located in the [`metagenomics/pipeline-scripts/` directory](https://github.com/KPU-AGC/metagenomics/tree/main/pipeline-scripts). Take a look at the revisions to see the editing history.

## Table of Contents
* [Requirements](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#requirements)
* [Prelude](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#prelude)
  * [QIIME2 artifacts](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#qiime-2-artifacts)
  * [Filename conventions](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#filename-conventions)
  * [Metadata](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#metadata)
  * [Jobs in parallel](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#jobs-in-parallel)
  * [I/O variables](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#io-variables)
  * [Activate the eonda environment](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#activate-the-conda-environment)
* [1. Import and demultiplex](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#1-import-and-demultiplex)
  * [1.1 Import as Casava 1.8 paired-end](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#11-import-as-casava-18-paired-end)
  * [1.2 Trim (phased/pooled/multiplexed) primers with cutadapt](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#12-trim-phasedpooledmultiplexed-primers-with-cutadapt)
  * [1.3 Visualize trimming and quality Scores](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#13-visualize-trimming-and-quality-scores)
* [2A. Filter and denoise with deblur](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#2a-filter-and-denoise-with-deblur)
  * [2A.1 Joining paired end reads](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#2a1-joining-paired-end-reads)
  * [2A.2 Quality score filtering](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#2a2-quality-score-filtering)
  * [2A.3 Deblur denoising](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#2a3-deblur-denoising)
* [2B. Filter and denoise with DADA2](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#2b-filter-and-denoise-with-dada2)
  * [2B.1 DADA2 denoising](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#2b1-dada2-denoising)
* [3. Open-reference OTU clustering](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#3-open-reference-otu-clustering)
  * [3.1 Choosing an OTU clustering method](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#31-choosing-an-otu-clustering-method)
  * [3.2 Open-reference OTU clustering with vsearch](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#32-open-reference-otu-clustering-with-vsearch)
* [4. Chimera filtering and abundance filtering](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#4-chimera-filtering-and-abundance-filtering)
  * [4.1 _De novo_ chimera filtering with uchime](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#41-de-novo-chimera-filtering-with-uchime)
  * [4.2 Filtering the feature tables and sequences to non-chimeric sequences](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#42-filtering-the-feature-tables-and-sequences-to-non-chimeric-sequences)
* [5. Taxonomic classification](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#5-taxonomic-classification)
  * [5.1 Acquiring a trained taxonomic classifier](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#51-acquiring-a-trained-taxonomic-classifier)
  * [5.2 Feature classifying with trained naive Bayes classifier and sklearn](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#52-feature-classifying-with-trained-naive-bayes-classifier-and-sklearn)
* [6. Plotting taxonomic composition](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#6-plotting-taxonomic-composition)
* [7. Phylogenetic tree](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#7-phylogenetic-tree)
* [8. Alpha and beta diversity](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#8-alpha-and-beta-diversity)
  * [8.1 Alpha diversity](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#81-alpha-diversity)
  * [8.2 Beta diversity](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#82-beta-diversity)
* [9. ANCOM](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#9-ancom)
* [FAQ](https://github.com/KPU-AGC/metagenomics/wiki/General-16S-SOP-v1.3-(qiime2-2022.8)#faq)

![qiime-analysis](https://user-images.githubusercontent.com/90236200/202530145-acc06bbb-ea2f-4dca-9ec1-7fe5087ed8db.png)

#### **Figure 1.** Pipeline overview for this general protocol.

## Requirements
This protocol is written to be used with QIIME2 (v2022.8) which can be installed using conda [official QIIME2 documentation](https://docs.qiime2.org/2022.8/install/native/#install-qiime-2-within-a-conda-environment). Although the protocol will likely still work with future versions, please keep in mind that the commands and behaviours may have slightly changed.

## Prelude

### QIIME 2 artifacts
As you continue through the protocol, you may notice that QIIME2 files have special file extensions. The `.qza` extension denotes a QIIME2 artifact (which is essentially a disguised `.zip` file). These files are the inputs and outputs of QIIME2 plugins and is usefully contained to keep track of provenance. To access the contents of these files, use the `qiime tools` plugins ([official QIIME2 documentation](https://docs.qiime2.org/2022.8/tutorials/utilities/)). The `.qzv` extension denotes a QIIME2 visualization. These can be visualized with [QIIME2's web viewer](https://view.qiime2.org/), or natively via the command `qiime tools view` (note that this requires a display and will likely not be possible with your conda environment in WSL2.

### Filename conventions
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

### Jobs in parallel
Some QIIME2 plugins can be run in parallel to better distribute processing. This is generally more computationally efficient but be careful with how many cores you decide to allot for the pipeline. Set this to 1 if you are unsure.

```
NCORES=4
```

### I/O variables
To make things slightly easier, especially for testing different plugins, variables can be set for the input and output directories.

```
INPUT_DIR="raw-data"
OUTPUT_DIR="output"
```

### Activate the conda environment
Not having the correct conda environment active is a very common and easy source of error. If the conda environment is not active, all commands will fail as QIIME2 is not recognized as installed. If QIIME2 was installed using the tutorial in OneNote, or the [official QIIME2 docs](https://docs.qiime2.org/2022.8/install/), use the following command to activate the conda environment:

```
conda activate qiime2-2022.8
```


## 1. Import and demultiplex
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

* `--p-anywhere-f`/`--p-anywhere-r` specify the "adapter" or primer sequences that can be found anywhere in the forward and reverse reads, respectively.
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
### 1.3 Visualize trimming and quality scores
At this point it's good practice to visualize the results of the trimming. Again, these can be viewed using [QIIME2's web viewer](https://view.qiime2.org/), or natively via the command `qiime tools view`.

```
qiime demux summarize \
    --i-data $OUTPUT_DIR/reads_trimmed.qza \
    --o-visualization $OUTPUT_DIR/reads_trimmed_summary.qzv
```


## 2A. Filter and denoise with deblur

### 2A.1 Joining paired and reads
Prior to denoising (which is the next step), the paired reads must be joined with the following command:
```
qiime vsearch join-pairs \
    --i-demultiplexed-seqs $OUTPUT_DIR/reads_trimmed.qza \
    --o-joined-sequences $OUTPUT_DIR/reads_trimmed_joined.qza
```

### 2A.2 Quality score filtering
It's good practice at this point to perform some quality filtering. This command will take the joined paired reads and filter them using their quality scores:
```
qiime quality-filter q-score \
    --i-demux $OUTPUT_DIR/reads_trimmed_joined.qza \
    --o-filter-stats $OUTPUT_DIR/filt_stats.qza \
    --o-filtered-sequences $OUTPUT_DIR/reads_trimmed_joined_filt.qza
```

### 2A.3 Deblur Denoising
Deblur is used to denoise the reads and trim sequences to a certain length, discarding sequences that are too short.
```
qiime deblur denoise-16S \
    --i-demultiplexed-seqs $OUTPUT_DIR/reads_trimmed_joined_filt.qza \
    --p-trim-length 270 \
    --p-sample-stats \
    --p-min-reads 1 \
    --p-jobs-to-start $NCORES \
    --output-dir $OUTPUT_DIR/deblur-output
```
* `--p-trim-length` specifies the minimum and trimming length.
* `--p-sample-stats` will produce sample statistics from the denoising operation.
* `--p-min-reads` specifies the minimum number of reads for a feature to be retained.

## 2B. Filter and denoise with DADA2

### 2B.1 DADA2 denoising
DADA2 is a denoising method that is more natively adapted to Illumina paired-end amplicon sequencing. As a result of this, the setup is much more straightforward -- there is no read joining or quality filtering. As part of its Illumina sequencing support, this method also takes into account PhiX spiking. One downside is that this method is much more computationally intensive.

```
qiime dada2 denoise-paired \
    --i-demultiplexed-seqs $OUTPUT_DIR/reads_trimmed_joined_filt.qza \
    --p-trunc-len-f 270 \
    --p-trunc-len-r 210 \
    --p-max-ee-f 2 \
    --p-max-ee-r 3 \
    --p-n-threads $NCORES \
    --output-dir $OUTPUT_DIR/deblur-output
```

* `--p-trunc-len-f`/`--p-trunc-len-r` specifies the length at which sequences should be truncated in the forward and reverse reads, respectively. 270 bp for the forward reads and 210 bp for the reverse reads are generalized for Illumina paired-end 2x150bp amplicon sequencing, but it would be beneficial to customize this as needed.
* `--p-max-ee-f`/`--p-max-ee-r` specifies the number of acceptable errors in the forward and reverse reads, respectively.

## 3. OTU clustering
### 3.1 Choosing an OTU clustering method
Although our lab protocols tend towards open-reference OTU clustering, there are some merits to using the other kinds as well. QIIME has a useful set of pros and cons that are paraphrased here ([official QIIME documentation](http://qiime.org/tutorials/otu_picking.html)).

**_De novo_ OTU clustering**: _De novo_ clustering performs clustering on all reads against just each other, i.e. without using a reference database of reads.

  * **PROS**: all reads clustered

  * **CONS**: speed; very slow

**Closed-reference OTU clustering**: In closed-reference OTU clustering, reads are clustered according to a reference database of reads. Reads that are not clustered are discared. 

  * **PROS**: fastest method; taxonomy is well-curated

  * **CONS**: no novel diversity

**Open-reference OTU clustering**: In open-reference OTU clustering, reads are initially clustered using a reference database of reads. Reads that are not clustered are instead put through _de novo_ OTU clustering.

  * **PROS**: all reads clustered

  * **CONS**: slow

### 3.2 Open-reference OTU clustering with vsearch 
After filtering and denoising, the sequences which are somewhat similar to each other are clustered into operational taxonomy units (OTUs). QIIME2 provides 3 methods for OTU clustering: (1) _de novo_ OTU clustering; (2) closed-reference OTU clustering; (3) open-reference OTU clustering.

```
qiime vsearch cluster-features-open-reference \
    --i-sequences $OUTPUT_DIR/deblur-output/representative_sequences.qza \
    --i-table $OUTPUT_DIR/deblur-output/table.qza \
    --i-reference-sequences $REFERENCE_SEQUENCES \
    --p-perc-identity 0.97 \
    --p-threads $NCORES \
    --output-dir $OUTPUT_DIR/cluster-output
```

* `--p-perc-identity` specifies the threshold for clustering against the reference. 97% is a standard threshold value.




## 4. Chimera filtering and abundance filtering

### 4.1 _De novo_ chimera filtering with uchime
Chimeric sequences are sequences that are erroneously formed by two biological sequenced being joined together. This occurs during PCR reactions and is common in amplicon sequencing because of how similar the amplified sequences are. It may be somewhat self-explanatory that analysis should discard chimeric sequences.

The following command uses uchime to identify chimeric sequences _de novo_. Alternatively, `uchime-ref` can be used to perform reference-based chimera filtering with vsearch ([official QIIME2 documentation](https://docs.qiime2.org/2022.8/plugins/available/vsearch/uchime-ref/)).
```
qiime vsearch uchime-denovo \
    --i-table $OUTPUT_DIR/cluster-output/clustered_table.qza \
    --i-sequences $OUTPUT_DIR/cluster-output/clustered_sequences.qza \
    --output-dir $OUTPUT_DIR/chimera-filter-output
```

### 4.2 Filtering the feature tables and sequences to non-chimeric sequences
After identifying the non-chimeric sequences, the feature tables containing sequences and features must also be filtered to only include non-chimeras. The following set of commands will perform filtering on both the resulting feature table and sequences from OTU clustering.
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

## 5. Taxonomic classification

### 5.1 Acquiring a trained taxonomic classifier


### 5.2 Feature classifying with trained naive Bayes classifier and sklearn
At this point, all the clustering and chimera filtering is complete, but clusters do not have any taxonomic classification -- they are identifiable only by hashes or unique identifiers. For downstream analysis, it is useful (read: necessary) to taxonomically classify the clusters. This method uses a pre-trained naive Bayes classifier. It is important at this stage to be aware of the dataset that the classifier was trained on -- e.g., the database of reference sequences or the region of the marker gene used.


**Note**: This is absolutely the most computationally intensive step of this protocol. If not enough memory has been allocated to this process, this script will definitely crash and none of the subsequent plugins will work.

```
qiime feature-classifier classify-sklearn \
    --i-reads $OUTPUT_DIR/cluster-output/clustered_sequences_nonchimeric.qza \
    --i-classifier $CLASSIFIER \
    --p-n-jobs $NCORES \
    --output-dir $OUTPUT_DIR/taxa
```

## 6. Plotting taxonomic composition

```
qiime taxa barplot \
    --i-table $OUTPUT_DIR/cluster-output/clustered_table_nonchimeric_decontam.qza \
    --i-taxonomy $OUTPUT_DIR/taxa/classification.qza \
    --m-metadata-file $METADATA \
    --o-visualization $OUTPUT_DIR/taxa/taxa_barplot.qzv
```

## 7. Phylogenetic tree

```
qiime phylogeny align-to-tree-mafft-fasttree \
    --i-sequences $OUTPUT_DIR/cluster-output/clustered_sequences_nonchimeric.qza \
    --p-n-threads $NCORES \
    --output-dir $OUTPUT_DIR/tree
```

## 8. Alpha and beta diversity

### 8.1 Alpha diversity

### 8.2 Beta diversity

## 9. ANCOM

### 9.1 Collapsing taxonomy
```
qiime taxa collapse \
    --i-table $OUTPUT_DIR/cluster-output/clustered_table_nonchimeric_decontam.qza \
    --i-taxonomy $OUTPUT_DIR/taxa/classification.qza \
    --p-level 6 \
    --o-collapsed-table $OUTPUT_DIR/taxa/collapsed_taxonomy.qza
```

### 9.2 Adding pseudocounts for funsies
```
qiime composition add-pseudocount \
   --i-table $OUTPUT_DIR/taxa/collapsed_taxonomy.qza \
   --p-pseudocount 1 \
   --o-composition-table $OUTPUT_DIR/cluster-output/clustered_table_pseudocount.qza
```

### 9.3 ANCOM
```
qiime composition ancom \
   --i-table $OUTPUT_DIR/cluster-output/clustered_table_pseudocount.qza \
   --m-metadata-file $METADATA \
   --m-metadata-column $CATEGORY \
   --output-dir $OUTPUT_DIR/ancom_output
```

## FAQ