## Analysis modules

VDJtools software package contains a comprehensive set of immune repertoire post-analysis routines, which are subdivided into several analysis modules. Each module's section provides command line usage syntax and parameter descriptions for each of the routines, as well as output example and description.

|Module|Routine|Description
|------|-------|-----------
|[Basic](https://github.com/mikessh/vdjtools/wiki/Modules-basic)||Summary statistics, spectratyping, etc
||[CalcBasicStats](https://github.com/mikessh/vdjtools/wiki/Modules-basic#calcbasicstats)|Computes summary statistics for samples: read counts, mean clonotype sizes, number of non-functional clonotypes, etc
||[CalcSegmentUsage](https://github.com/mikessh/vdjtools/wiki/Modules-basic#calcsegmentusage)|Computes Variable (V) and Joining (J) segment usage vectors
||[CalcSpectratype](https://github.com/mikessh/vdjtools/wiki/Modules-basic#calcspectratype)|Computes spectratype, the distribution of clonotype abundance by CDR3 sequence length
||[PlotFancySpectratype](https://github.com/mikessh/vdjtools/wiki/Modules-basic#plotfancyspectratype)|Plots spectratype explicitly showing top N clonotypes
||[PlotFancyVJUsage](https://github.com/mikessh/vdjtools/wiki/Modules-basic#plotfancyvjusage)|Plots the frequency of different V-J pairings
||[PlotSpectratypeV](https://github.com/mikessh/vdjtools/wiki/Modules-basic#plotspectratypev)|Plots distribution of V segment abundance by resulting CDR3 sequence length
|[Diversity](https://github.com/mikessh/vdjtools/wiki/Modules-diversity)||Repertoire richness and diversity
||[PlotQuantileStats](https://github.com/mikessh/vdjtools/wiki/Modules-diversity#plotquantilestats)|Visualizes repertoire clonality
||[RarefactionPlot](https://github.com/mikessh/vdjtools/wiki/Modules-diversity#rarefactionplot)|Plots rarefaction analysis results
||[CalcDiversityStats](https://github.com/mikessh/vdjtools/wiki/Modules-diversity#calcdiversitystats)|Computes repertoire diversity estimates
|[Intersection](https://github.com/mikessh/vdjtools/wiki/Modules-intersection)||Clonotype overlap between samples
||[IntersectPair](https://github.com/mikessh/vdjtools/wiki/Modules-intersection#intersectpair)|Computes intersection between a pair of samples
||[BatchIntersectPair](https://github.com/mikessh/vdjtools/wiki/Modules-intersection#batchintersectpair)|Computes pairwise intersections for a list of samples
||[BatchIntersectPairPlot](https://github.com/mikessh/vdjtools/wiki/Modules-intersection#batchintersectpairplot)|Plots results of batch intersection
||[IntersectSequential](https://github.com/mikessh/vdjtools/wiki/Modules-intersection#intersectsequential)|Intersects an ordered list of samples
||[PoolSamples](https://github.com/mikessh/vdjtools/wiki/Modules-intersection#poolsamples)|Pools several samples together
|[Manipulation](https://github.com/mikessh/vdjtools/wiki/Modules-manipulation)||Filtering and resampling
||[FilterNonFunctional](https://github.com/mikessh/vdjtools/wiki/Modules-manipulation#filternonfunctional)|Filters non-functional clonotypes
||[DownSample](https://github.com/mikessh/vdjtools/wiki/Modules-manipulation#downsample)|Performs down-sampling
||[ApplySampleAsFilter](https://github.com/mikessh/vdjtools/wiki/Modules-manipulation#applysampleasfilter)|Given a list of samples filters clonotypes that are present in a specified sample
||[Decontaminate](https://github.com/mikessh/vdjtools/wiki/Modules-manipulation#decontaminate)|Filters possible cross-sample contamination
|[Annotation](https://github.com/mikessh/vdjtools/wiki/Modules-annotation)||Clonotype annotation
||[ScanDatabase](https://github.com/mikessh/vdjtools/wiki/Module-annotations#scandatabase)|Queries a database containing clonotype of known antigen specificity 

***

## Common parameters

There are several parameters that are commonly used among analysis routines:

|Shorthand | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Long&nbsp;name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Argument | Description
|:-----------:|:-----------:|:----------:|------------
|`-S`|`--software`|string|Software used to process RepSeq data. Currently supported: `mitcr`,`migec`,`igblast` and `simple`. See [Formats](https://github.com/mikessh/vdjtools/wiki/Input#formats) section
|`-m`|`--metadata`|path|Path to metadata file. Should point to a tab-delimited file with the first two columns containing sample path and sample id respectively, and the remaining columns containing user-specified data. See [Metadata](https://github.com/mikessh/vdjtools/wiki/Input#metadata) section
|`-i`|`--intersect-type`|string| [Intersection type](https://github.com/mikessh/vdjtools/wiki/Input#intersection-type), that specifies which clonotype features (CDR3 sequence, V/J segments, hypermutations) will be compared when checking if two clonotypes match. Allowed values: `strict`,`nt`,`ntV`,`ntVJ`,`aa`,`aaV`,`aaVJ` and `aa!nt`.
|`-h`|`--help`|| Brings up the help message for selected routine
|`-p`|`--plot`|| (_plotting_) Enable plotting for routines that supports it. See [this](https://github.com/mikessh/vdjtools/wiki/Installation#plotting-routines) section.
|`-f`|`--factor`|string|(_plotting_) Name of the sample metadata column that should be treated as factor. If the name contains spaces, the argument should be surrounded with double quotes, e.g. `-f "Treatment type"`
|`-n`|`--factor-numeric`||(_plotting_) Treat the factor as numeric?
|`-l`|`--label`|string|(_plotting_) Name of the sample metadata column that should be treated as label. If the name contains spaces, the argument should be surrounded with double quotes, e.g. `-l "Patient id"`