Welcome to the Pipeline-miRNA wiki!

Create the sample sheet

You can find an example of a sample sheet in the pipeline folder (`samplesheet.tsv`), it contain the following columns

|Column name|Description|
|---|---|
|rawsample|An unique identifier of the raw samples|
|sample_name|An unique identifier for the samples|
|lane|Lane number, for multi-lane data|
|read1|filename for the first read rawsample|

Some hints how to populate the samplesheet easily. We assume that your files are named consistently (meaning, file names are such that different levels can be split easily.) If your files are not labeled nicely, this would be a good timepoint to do some manual (or automatic) filename curation.

First, we create the column content for the rawsample like this

```
ls FASTQ/RAW/ | cut -d'_' -f1-4 | uniq > rawsample
```

Alternative, if there are different styles how file names are created, it might be better to use a 'double' delimiter, e.g. at `_S` for the sample name and `_R` for the rawfile name. In that case use `awk` like this `ls FASTQ/RAW | awk -F'_R' '{ print $1 }'`

Then, we proceed with the other columns in a similar way (here, we operate then on the `rawsample`-file, to ensure the correct number of rows.

``` 
# Create the column files
  ls FASTQ/RAW | awk -F'_R' '{ print $1 }'| sort | uniq > rawsample
  awk -F'_S[0-9]' '{ print $1 }' rawsample > sample_name
  awk -F'_L' '{ print "L"$2 }' rawsample > lane
# Paste the proper file endings to the rawsamples
  sed -e 's/$/_R1_001.fastq.gz/' rawsample > read1
# Combine the files
  paste -d'\t' rawsample sample_name lane read1 > samplesheet.tsv
# Add the header line
  sed -i '1s/^/rawsample\tsample_name\tlane\tread1\n/' samplesheet.tsv
# Remove the temporary files
  rm rawsample sample_name lane read1
```


You can download the corresponding tRNA reference file from here:

http://gtrnadb.ucsc.edu/index.html

The PhiX genome you will get from here:


The mature and hairpin.fa files you will get from here:
https://www.mirbase.org/

We can also provide sample information to the pipeline. The information is then used to add colours to the PCA et al plots. For that, create a sample info file in the format:

1. first column needs to contain the sample name
2. consecutive columns contain group information
3. Header line required, first column name e.g. sampleID, and the consecutive columns contain the corresponding grouping information like this:
4. The file need to be tab-separated

```
sampleID    group    time
sample_1    1    T1
sample_2    1    T2
sample_3    2    T1
sample_4    2    T2
```