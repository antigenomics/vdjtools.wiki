## Analysis modules

VDJtools software package contains a comprehensive set of immune repertoire post-analysis routines, which are subdivided into several analysis modules. This section provides command line usage syntax and parameter descriptions for each of the routines, as well as output example and description. All commands should start with
```
java -jar vdjtools.jar
```
which is dropped from description for simplicity.

## Common parameters

There are several parameters that are commonly used among analysis routines:

|Shorthand | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Long&nbsp;name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Argument | Description
|:-----------:|:-----------:|:----------:|------------
|`-S`|`--software`|string|Software used to process RepSeq data. Currently supported: `mitcr`,`migec`,`igblast` and `simple`. See [Formats](https://github.com/mikessh/vdjtools/wiki/Input#formats) section
|`-m`|`--metadata`|path|Path to metadata file. See [Metadata](https://github.com/mikessh/vdjtools/wiki/Input#metadata) section
|`-i`|`--intersect-type`|string| [Intersection type](https://github.com/mikessh/vdjtools/wiki/Input#intersection-type), that specifies which clonotype characteristics will be used when checking if two clonotypes match.
|`-p`|`--plot`|| (_plotting_) Enable plotting for routines that supports it. See [this](https://github.com/mikessh/vdjtools/wiki/Installation#plotting-routines) section.
|`-f`|`--factor`|string|(_plotting_) Name of the sample metadata column that should be treated as factor
|`-n`|`--factor-numeric`||(_plotting_) Treat the factor as numeric?
|`-l`|`--label`|string|(_plotting_) Name of the sample metadata column that should be treated as label

## Basic
### CalcBasicStats
This routine computes a set of basic sample statistics. 
Command line usage:
```
CalcBasicStats [options] [sample1.txt sample2.txt sample3.txt ... if -m is not specified] output_prefix
```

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
