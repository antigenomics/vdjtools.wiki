## Intersect/subtract a sample from sample collection

Retains/filters out all clonotypes found in a given sample (S) from other samples. Useful when S contains some specific cells of interest e.g. tumor-infiltrating T-cells or sorted tetramer+ T-cells.

### Usage example

```
java -cp vdjtools-1.0-SNAPSHOT.jar com.antigenomics.vdjtools.intersection.ApplySampleAsFilter \
-S mitcr -n filter_sample.txt sample1.txt sample2.txt out_filter
```

### Arguments

```-S mitcr``` indicates input data format as MiTCR 

```-n``` negative filtering, only clonotypes present in "filter_sample.txt" will be retained in input samples ("sample*.txt"). If this option is not set, the script will yield only clonotypes that are not present in "filter_sample.txt".

Those arguments are followed by at least two sample file names and output prefix ("out_filter")

### Tabular output

* "out_filter_sample*.txt" containing clonotypes that have passed filtering

* "out_filter_summary.txt" summary containing frequency and number of clonotypes that were filtered out