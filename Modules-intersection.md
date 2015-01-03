## Intersection
### IntersectPair

Intersects clonotype lists from a pair of samples.

**Command line usage**

```
java -Xmx4G -jar vdjtools.jar IntersectPair [options] sample1.txt sample2.txt output_prefix
```

**Parameters**

|Shorthand | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Long&nbsp;name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Argument | Description
|:-----------:|:-----------:|:----------:|------------
|`-S`|`--software`|string|Input format. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
|`-i`|`--intersect-type`|string| Sample intersection rule. Defaults to `strict`. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
|`-t`|`--top`|int|Number of top clonotypes to visualize explicitly on stack are plot and provide in the collapsed joint table. Should not exceed 100, default is 20
|`-p`|`--plot`||Turns on plotting. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
|`-h`|`--help`||Display help message

**Tabular output**

Two joint clonotype abundance tables with `paired.[intersection type shorthand].table.txt` and `paired.[intersection type shorthand].table.collapsed.txt` suffices are generated. The latter one is collapsed up to top N clonotypes. See **tabular output** in [IntersectSequential](https://github.com/mikessh/vdjtools/wiki/Modules#intersectsequential) section for detailed description of table fields.

A summary table (`paired.[intersection type shorthand].summary.txt` suffix) containing information on sample overlap size, etc, is also provided. See tabular output in [BatchIntersectPair](https://github.com/mikessh/vdjtools/wiki/Modules#batchintersectpair) section for details.

**Graphical output**

A composite plot having `paired.[intersection type shorthand].scatter.pdf` suffix is generated. It contains a scatterplot of clonotype abundances that show overlapping clonotypes and a linear regression. Point size is scaled to clonotype abundance. The plot also contains two marginal histograms each composed of the overlapping (red) and total clonotype (grey) abundance distributions in corresponding sample. Histograms are weighted by clonotype abundance, i.e. they show read distribution by clonotype size.

[[/images/modules/intersect-pair-scatter.png]]

The second plot file with `.paired.[intersection type shorthand].table.collapsed.pdf` suffix contains a clonotype abundance stack area plot. It shows details for top N clonotypes, as well as collapsed ("NotShown") and non-overlapping ("NonOverlapping") clonotypes. Clonotype CDR3 amino acid sequence is plotted against the sample where the clonotype reaches maximum abundance. 

[[/images/modules/intersect-pair-stack.png]]

***

### BatchIntersectPair

Performs clonotype list intersections between all possible pairs of provided samples. At least 3 samples should be provided. Note that this is one of most memory-demanding routines, as it will load all samples into memory at once (unless used with `--low-mem` option). While this tool provides only a tabular output, it should be used together with [BatchIntersectPairPlot](https://github.com/mikessh/vdjtools/wiki/Modules#batchintersectpairplot) which performs cluster analysis and visualization.

**Command line usage**

```
java -Xmx4G -jar vdjtools.jar BatchIntersectPair \
[options] [sample1.txt sample2.txt sample3.txt ... if -m is not specified] output_prefix
```

**Parameters**

|Shorthand | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Long&nbsp;name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Argument | Description
|:-----------:|:-----------:|:----------:|------------
|`-S`|`--software`|string|Input format. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
|`-m`|`--metadata`|path|Path to metadata file. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
|`-i`|`--intersect-type`|string| Sample intersection rule. Defaults to `aa`. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
| |`--low-mem`||Low memory mode, will keep only a pair of samples in memory during execution, but run much slower.
|`-h`|`--help`||Display help message

**Tabular output**

A table suffixed `intersect.batch.[intersection type shorthand].summary.txt` with a comprehensive information on sample pair intersections is generated. This table is non-redundant: it contains `N * (N - 1) / 2` rows corresponding to upper diagonal of matrix of possible pairs `(i,j)`. Table layout is given below.

|General info
|-----

|Column|Description
|------|-----------
|1_sample_id|First sample unique identifier
|2_sample_id|Second sample unique identifier
|div1|Total number of clonotypes in the first sample after identical clonotypes are collapsed based on intersection type `-i`
|div2|Same as above, second sample
|div12|Number of overlapping clonotypes
|div21|Same as above
|count1|Total number of reads in the first sample
|count2|...
|count12|For clonotypes **overlapping** between two samples: total number of reads they have in the **first** sample
|count21|...
|freq1|Total clonotype relative abundance for the first sample (should be 1.0 if sample is unaltered)
|freq2|...
|freq12|For clonotypes **overlapping** between two samples: their sum of relative abundances in the **first** sample
|freq21|...

|Overlap metrics
|-----

|Column|Description
|------|-----------
|R|Correlation between relative abundances of overlapping clonotypes in first and second samples
|D|The diversity of overlap, equals to `div12 / (div1 * div2)`
|F|Relative abundance of overlapping clonotypes, equals to `sqrt(freq1*freq2)`
|F2|Given fi1 and fi2 are the frequency of i'th overlapping clonotype in sample 1 and 2 respectively, equals to `sum(sqrt(fi1 * fi2), i=1..div12)`
|vJSD|[Jensen-Shannon divergence](https://www.cise.ufl.edu/~anand/sp06/jensen-shannon.pdf) of Variable segment usage distribution between two samples
|vjJSD|Same as above for the concatenated Variable and Joining segment usage distributions, i.e. histograms with `#V unique segments + #J unique segments` bins each
|vj2JSD|Same as above for the Variable-Joining junction usage matrix, i.e. histograms with `#V unique segments * #J unique segments` bins each
|sJSD|Jensen-Shannon divergence of spectratypes

|Sample metadata
|-----

|Column|Description
|------|-----------
|1_...|First sample metadata columns. See [Metadata](https://github.com/mikessh/vdjtools/wiki/Input#metadata) section
|2_...|Second sample metadata columns

**Graphical output**

none

***

### BatchIntersectPairPlot

This routine provides cluster analysis and plotting for BatchIntersectPair output. Note that this routine requires 1) setting input file prefix same as the output prefix of BatchIntersectPair and 2) setting the same `-i` argument.

**Command line usage**

```
java -Xmx4G -jar vdjtools.jar BatchIntersectPairPlot \
[options] batch_intersect_pair_output_prefix [output_prefix]
```

**Parameters**

|Shorthand | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Long&nbsp;name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Argument | Description
|:-----------:|:-----------:|:----------:|------------
|`-m`|`--measure`|string|Specifies which sample overlap metric to use. Defaults to `F2`. Allowed values: `R`,`D`,`F`,`F2`,`vJSD`,`vjJSD`,`vj2JSD` and `sJSD`. See tabular output of BatchIntersectPair for details. 
|`-i`|`--intersect-type`|string| Intersection type, should be the same as used in BatchIntersectPair. Defaults to `aa`. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
|`-f`|`--factor`|string|Specifies plotting factor. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
|`-n`|`--numeric`||Specifies if plotting factor is numeric. Also determines how the post-hoc tests for relation between factor value and clustering are performed. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
|`-l`|`--label`|string|Specifies label used for plotting. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
|`-h`|`--help`||Display help message

**Tabular output**

Three auxillary tables are generated:
* Table suffixed `mds.coords.[value of -i argument].[value of -m argument].txt` contains coordinates of samples computed using multi-dimensional scaling (MDS)
* In case `-n` is not specified a table suffixed `perms.[value of -i argument].[value of -m argument].txt` contains results of within- and between-cluster distances generated using sample label permutation
* In case `-k` is specified, a table suffixed `hc.cut$k.[value of -i argument].[value of -m argument].txt` is generated. It contains cluster labels for samples obtained using dendrogram cutting

**Graphical output**

Hierarchical clustering output is stored in a file suffixed `hc.[value of -i argument].[value of -m argument].pdf`. Clustering is performed using `hcl` util in R with default parameters. Distances are scaled as `-log10(.)` and `(1-.)/2` for relative overlap size and correlation respectively; in case of Jensen-Shannon divergence no scaling is performed. Node colors correspond to factor value.

[[/images/modules/intersect-batch-dendro.png]]

Multi-dimensional scaling is performed using `isoMDS` function from `MASS` R package with number of dimensions set as `k=2`. The file is suffixed `mds.coords.[value of -i argument].[value of -m argument].pdf`.

[[/images/modules/intersect-batch-mds.png]]

A plot showing the significance of sample distances within- and between-groups is generated in case the factor is non-numeric (`-n`). It contains a histogram of distances obtained using permutations with red vertical line indicating the observed distance and P-value. The file is suffixed `perms.[value of -i argument].[value of -m argument].pdf`.

[[/images/modules/intersect-batch-perms.png]]

***

### IntersectSequential

This routine performs an all-vs-all intersection between an ordered list of samples for clonotype tracking purposes. Users can specify clonotypes from which sample to trace, e.g. the pre-therapy sample. Alternatively, the output will contain all clonotypes present in at lease 2+ samples.

**Command line usage**

```
java -Xmx4G -jar vdjtools.jar IntersectSequential \
[options] [sample1.txt sample2.txt sample3.txt ... if -m is not specified] output_prefix
```

**Parameters**

|Shorthand | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Long&nbsp;name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Argument | Description
|:-----------:|:-----------:|:----------:|------------
|`-S`|`--software`|string|Input format. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
|`-m`|`--metadata`|path|Path to metadata file. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
|`-i`|`--intersect-type`|string| Sample intersection rule. Defaults to `strict`. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
|`-f`|`--factor`|string|Specifies factor that should be treated as time variable. Factor values should be numeric. Defaults to 'time'. If such column is not present in metadata, time points are taken either from values provided with `-s` argument or sample order. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
|`-x`|`--track-sample`|integer|A zero-based index of time point to track. If not provided, will consider all clonotypes that were detected in 2+ samples
|`-s`|`--sequence`|`[t1,t2,...]`|Time point sequence. Unused if -m is specified. If not specified, either time values from metadata, or sample indexes (as in command line) are used.
|`-t`|`--top`|int|Number of top clonotypes to visualize explicitly on stack are plot and provide in the collapsed joint table. Should not exceed 100, default is 200
|`-p`|`--plot`||Turns on plotting. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
|`-h`|`--help`||Display help message

**Tabular output**

Summary table suffixed `sequential.[value of -i argument].summary.txt` is created with the following columns.

|Column|Description
|------|-----------
|1_sample_id|First sample unique identifier
|2_sample_id|Second sample unique identifier
|value|Value of the intersection metric
|metric|Metric type: `diversity`, `frequency` or `count`. Metrics correspond to the number of unique clonotypes, total frequency and total read count for clonotypes overlapping between first and second sample. In case tracking is on (`-x`), only clonotypes present in tracked sample are counted.
|1_time|Time value for the first sample
|2_time|Time value for the second sample
|1_...|First sample metadata columns. See [Metadata](https://github.com/mikessh/vdjtools/wiki/Input#metadata) section
|2_...|Second sample metadata columns

Two joint clonotype abundance tables with `sequential.[intersection type shorthand].table.txt` and `sequential.[intersection type shorthand].table.collapsed.txt` suffices are generated. The latter one is collapsed up to top N clonotypes. Those tables contain the following columns.

> NOTE: When several clonotype variants are present in samples that correspond to the same clonotype under `-i` conditions (e.g. several Variable segment variants when `-i nt` is set), only the most frequent form is taket to final output.

|Column|Description
|------|-----------
|count|Clonotype count, normalized so that clonotypes with smallest frequency have count of `1`
|freq|Clonotype frequency, computed as geometric mean of clonotype frequencies in intersected samples. If clonotype is missing, its frequency is set to `1e-9`
|cdr3nt|CDR3 nucleotide sequence, see [Input](https://github.com/mikessh/vdjtools/wiki/Input) section
|cdr3aa|CDR3 amino acid sequence
|v|Variable segment
|d|Diversity segment
|j|Joining segment
|peak|Index of a time point at which given clonotype reaches its maximum frequency
|&lt;sample&nbsp;name&gt;|Frequency of a given clonotype at corresponding sample
|...|

**Graphical output**

Summary table is visualized in a plot file suffixed `sequential.[value of -i argument].summary.pdf`.

[[/images/modules/intersect-seq-summary.png]]

A plot file with `.sequential.[intersection type shorthand].stackplot.pdf` suffix contains a clonotype abundance stack area plot. It shows details for top N clonotypes, as well as collapsed ("NotShown") and non-overlapping ("NonOverlapping") clonotypes. Clonotype CDR3 amino acid sequence is plotted against the sample where the clonotype reaches maximum abundance. Clonotypes are colored by the peak position of their abundance profile.

[[/images/modules/intersect-seq-stackplot.png]]

Clonotype abundance for top N clonotypes is also visualized using heatmap (`.sequential.[intersection type shorthand].heatplot.pdf`). It also includes a dendrogram showing the clustering of clonotype abundance profiles. suffix contains a clonotype abundance stack area plot. Clonotypes that are missing in a given sample are shown with grey.

[[/images/modules/intersect-seq-heatplot.png]]

***

### PoolSamples

&lt;_UNDER DEVELOPMENT_&gt;