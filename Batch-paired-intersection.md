## Paired intersection of sample batch

aka all-vs-all intersection. Clonotypes are intersected according to pre-defined criteria, e.g. CDR3 sequence and Variable segment allele or CDR3 amino acid sequence.

### Usage example

With metadata

```
java -cp vdjtools-1.0-SNAPSHOT.jar com.antigenomics.vdjtools.intersection.BatchIntersectPair \
-S mitcr -m metadata.txt out_batch
```

With sample list

```
java -cp vdjtools-1.0-SNAPSHOT.jar com.antigenomics.vdjtools.intersection.BatchIntersectPair \
-S mitcr sample1.txt sample2.txt sample3.txt out_batch
```

### Arguments

```-S mitcr``` indicates input data format as MiTCR

By default intersection is performed via amino acid matching of CDR3 regions, one could specify multiple intersection modes using ```-i``` option, e.g. ```-i nt,aa,ntV,aa!nt```

```-m metadata.txt``` points to metadata table in tab-delimited format. See [metadata](https://github.com/mikessh/vdjtools/wiki/Metadata) section for details. Metadata columns will be appended to output tables to facilitate further analysis.

Those arguments should be followed by at least three sample file names and output prefix ("out_batch") if ```-m``` is not specified, or output prefix only otherwise.

### Tabular output

**out_batch_aa.txt** - a melted table for all unique sample pairs will be generated. It will hold sample ids, metadata fields for both samples in pair, and intersection statistics: number of intersected clonotypes, correlation of clonotype frequencies within intersection, etc.

### Graphical output

In order to visualize the intersection using sample clustering one should additionally call the plotting script,

```
java -cp vdjtools-1.0-SNAPSHOT.jar com.antigenomics.vdjtools.intersection.BatchIntersectPairPlot \
-f col -m F out_batch_aa.txt out_clust
```  

Here the ```-f col``` specifies that "col" field of metadata should be used as factor for coloring in cluster visualization. If "col" is numeric or semi-numeric with at least 3 numeric values, gradient coloring will be applied, otherwise a discrete color set based on factor values will be used.

The metric used for sample clustering is specified by ```-m``` argument, it could be overlap frequency (```F```), overlap diversity (```D```) or correlation within overlap (```R```)

**out_clust_hcl.pdf** will contain hierarchical clustering of samples

![hcl2](http://i.imgur.com/tfu32vC.png?1) ![hcl](http://i.imgur.com/n4Npelv.png?1)

**out_clust_mds.pdf** will contain sample scatterplot built using multidimensional scaling technique

![mds](http://i.imgur.com/mpzn0ri.png?1)