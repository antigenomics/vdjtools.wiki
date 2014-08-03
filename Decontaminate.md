## Remove cross-sample contamination

DNA contamination can occur at library prep stage or during solid phase of Illumina sequencing. Those could result in artificial shared clonotypes for samples sequenced on the same lane. If no sophisticated method to like paired-end barcoding is applied, it is highly recommended to filter those before performing any kind of cross-sample analysis. Clonotypes are intersected according to their CDR3 sequence and Variable segment allele

### Usage example

With metadata

```
java -cp vdjtools-1.0-SNAPSHOT.jar com.antigenomics.vdjtools.intersection.Decontaminate \
-S mitcr -m metadata.txt out_clean
```

With sample list

```
java -cp vdjtools-1.0-SNAPSHOT.jar com.antigenomics.vdjtools.intersection.Decontaminate \
-S mitcr sample1.txt sample2.txt sample3.txt out_dec
```

### Arguments

```-S mitcr``` indicates input data format as MiTCR 

```-r``` the maximal allowed ratio of maximum clonotype frequency to its frequency in a given sample for a clonotype to be filtered (default is ```-r 20```)

Those arguments are followed by at least two sample file names and output prefix ("out_dec")

### Tabular output

* "out_clean_sample*.txt" sample files filtered from contamination. Note: they are not thoroughly sorted and frequency is not re-normalized