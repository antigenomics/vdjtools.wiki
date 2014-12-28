## Analysis modules

VDJtools software package contains a comprehensive set of immune repertoire post-analysis routines, which are subdivided into several analysis modules. This section provides command line usage syntax and parameter descriptions for each of the routines, as well as output example and description.

## Common parameters

There are several parameters that are commonly used among analysis routines:

|Shorthand | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Long&nbsp;name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Argument | Description
|:-----------:|:-----------:|:----------:|------------
|`-S`|`--software`|string|Software used to process RepSeq data. Currently supported: `mitcr`,`migec`,`igblast` and `simple`. See [Formats](https://github.com/mikessh/vdjtools/wiki/Input#formats) section
|`-m`|`--metadata`|path|Path to metadata file. Should point to a tab-delimited file with the first two columns containing sample path and sample id respectively, and the remaining columns containing user-specified data. See [Metadata](https://github.com/mikessh/vdjtools/wiki/Input#metadata) section
|`-i`|`--intersect-type`|string| [Intersection type](https://github.com/mikessh/vdjtools/wiki/Input#intersection-type), that specifies which clonotype characteristics will be used when checking if two clonotypes match.
|`-h`|`--help`|| Brings up the help message for selected routine
|`-p`|`--plot`|| (_plotting_) Enable plotting for routines that supports it. See [this](https://github.com/mikessh/vdjtools/wiki/Installation#plotting-routines) section.
|`-f`|`--factor`|string|(_plotting_) Name of the sample metadata column that should be treated as factor
|`-n`|`--factor-numeric`||(_plotting_) Treat the factor as numeric?
|`-l`|`--label`|string|(_plotting_) Name of the sample metadata column that should be treated as label

## Basic
### CalcBasicStats
This routine computes a set of basic sample statistics, such as read counts, number of clonotypes, etc. 

**Command line usage**

```
java -Xmx4G -jar vdjtools.jar CalcBasicStats \
[options] [sample1.txt sample2.txt ... if -m is not specified] output_prefix
```

**Parameters**

|Shorthand | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Long&nbsp;name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Argument | Description
|:-----------:|:-----------:|:----------:|------------
|`-S`|`--software`|string|Input format. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
|`-m`|`--metadata`|path|Path to metadata file. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
|`-h`|`--help`||See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)

**Tabular output**

The following table with `.basicstats.txt` suffix is generated,

|Column|Description
|------|-----------
|...|Metadata columns. See [Metadata](https://github.com/mikessh/vdjtools/wiki/Input#metadata) section
|count|Number of reads in a given sample
|diversity|Number of clonotypes in a given sample
|mean_frequency|Mean clonotype frequency
|median_frequency|Median clonotype frequency
|nc_diversity|Number of non-coding clonotypes
|nc_frequency|Frequency of reads that belong to non-coding clonotypes
|mean_cdr3nt_length|Mean length of CDR3 nucleotide sequence. Weighted by clonotype frequency
|mean_insert_size|Mean number of inserted random nucleotides in CDR3 sequence. Characterizes V-J insert for receptor chains without D segment, or a sum of V-D and D-J insert sizes. Weighted by clonotype frequency
|mean_ndn_size|Mean number of nucleotides that lie between V and J segment sequences in CDR3. Weighted by clonotype frequency
|convergence|Mean number of unique CDR3 nucleotide sequences per a single CDR3 amino acid sequence they are translated to

**Graphical output**

none

### CalcSegmentUsage
### CalcSpectratype
### PlotFancySpectratype
### PlotFancyVJUsage
### PlotSpectratypeV
### FilterNonFunctional

## Diversity
### CalcDiversityStats
### RarefactionPlot
### DownSample

## Intersection
### IntersectPair
### BatchIntersectPair
### BatchIntersectPairPlot
### IntersectSequential
### PoolSamples
### ApplySampleAsFilter
### Decontaminate

## Annotation
### ScanDatabase
