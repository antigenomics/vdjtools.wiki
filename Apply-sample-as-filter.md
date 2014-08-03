## Intersect/subtract a sample from sample collection

### Usage example

```
java -cp vdjtools-1.0-SNAPSHOT.jar com.antigenomics.vdjtools.intersection.ApplySampleAsFilter \
-S mitcr -n filter_sample.txt sample1.txt sample2.txt test_filter
```

### Arguments

```-S mitcr``` indicates input data format as MiTCR 

```-n``` negative filtering, only clonotypes present in "filter_sample.txt" will be retained in input samples ("sample*.txt"). If this option is not set, the script will yield only clonotypes that are not present in "filter_sample.txt".

Those arguments are followed by at least two sample file names and output prefix ("test_filter")

### Tabular output

* "test_filter_sample*.txt" containing clonotypes that have passed filtering

* "test_filter_summary.txt" summary containing frequency and number of clonotypes that were filtered out