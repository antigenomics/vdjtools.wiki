## Paired intersection of sample batch

### Usage example

```
java -cp vdjtools-1.0-SNAPSHOT.jar com.antigenomics.vdjtools.intersection.BatchIntersectPair \
-S mitcr test_metadata.txt test_batch
```

### Arguments

```-S mitcr``` indicates input data format as MiTCR

By default intersection is performed via amino acid matching of CDR3 regions, one could specify multiple intersection modes using ```-I``` option, e.g. ```-I nt,aa,ntV,aa!nt```

The option is followed by metadata filename, of the following structure

| #file_name   | sample_id | group | ...
|--------------|-----------|-------|----
| sample_1.txt | sample_1  | 1     | ...
| sample_2.txt | sample_2  | 1     | ...
| sample_3.txt | sample_3  | 2     | ...
| sample_4.txt | sample_4  | 3     | ...
| ...          | ...       | ...   | ...

columns after **sample_id** are treated as metadata entries, they are appended to input and could be used further

### Tabular output

**test_aa.txt** - a melted table for all unique sample pairs will be generated. It will hold sample ids, metadata fields for both samples in pair, and intersection statistics: number of intersected clonotypes, correlation of clonotype frequencies within intersection, etc.

### Graphical output

In order to visualize the intersection using sample clustering one should additionally call the plotting script,

```
java -cp vdjtools-1.0-SNAPSHOT.jar com.antigenomics.vdjtools.intersection.BatchIntersectPairPlot \
-f group test_aa.txt test
```  

Here ```-f group``` specifies that group field of metadata should be used as factor for coloring in cluster visualization.

**test_hcl.pdf** will contain hierarchical clustering of samples

![hcl](http://i.imgur.com/ELTR1Gb.png)

**test_mds.pdf** will contain sample scatterplot built using multidimensional scaling technique

![mds](http://i.imgur.com/fZ2YAqv.png)