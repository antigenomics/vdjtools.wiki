# Introduction

VDJtools is an open-source Java/Groovy-based framework designed to facilitate analysis of immune repertoire sequencing (RepSeq) data. VDJtools also provides visualization capabilities via R language.

During my experience with RepSeq data analysis I've found myself surrounded by an overwhelming number in-house scripts and was re-inventing the bicycle too many times. Therefore I've decided to organize those scripts that are (presumably) of most use into a library that could be easily maintained, distributed and executed.

The framework is currently capable of processing the output of the following TCR/Ig markup software:

* MiTCR
* MiGEC/CdrBlast
* IgBlastWrapper


# Usage examples

## Cross-analysis of RepSeq samples

### Paired intersection

```
java -cp vdjtools-1.0-SNAPSHOT.jar com.antigenomics.vdjtools.intersection.IntersectPair -S mitcr -c 100 -p A5-S23.txt A6-I202ob.txt test_pair
```

```-S mitcr``` indicates input data format as MiTCR

```-c 100``` indicates that top 100 clonotypes should be subject to additional analyzed. In this case a table joint table for sample pair will be generated with all clonotypes below top 100 collapsed, as well as a stacked are plot 

```-p``` option turns on plotting

Those arguments are followed by two sample file names and output prefix ("test_pair")

The following tables will be generated:

* "test_pair_summary.txt" holding general info on intersection: number of intersected clonotypes, correlation of clonotype frequencies within intersection, etc

* "test_pair_collapsed.txt" holding collapsed joint clonotype frequency table for two samples

* "test_pair_table.txt" holding full joint clonotype frequency table for two samples

The following plots will be generated:

* "test_pair_scatter.pdf" with a scatterplot for intersected clonotypes and whole-sample marginal distributions. Note that both point size and marginal distributions are weighted by clonotype frequency

![scatter](http://i.imgur.com/nR3PiF4.png)

* "test_pair_difference.pdf" a stacked area plot visualizing difference between clonotype abundances in sample pair for top 100 clonotypes

![area](http://i.imgur.com/qkbXxOr.png)





