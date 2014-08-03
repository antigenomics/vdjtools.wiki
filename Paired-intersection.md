## Paired intersection

Reports basic intersection of two samples. Clonotypes are intersected according to their CDR3 sequence and Variable segment allele

### Usage example

```
java -cp vdjtools-1.0-SNAPSHOT.jar com.antigenomics.vdjtools.intersection.IntersectPair \
-S mitcr -c 100 -p A5-S23.txt A6-I202ob.txt out_pair
```

### Arguments

```-S mitcr``` indicates input data format as MiTCR

```-c 100``` indicates that top 100 clonotypes should be subject to additional analyzed. In this case a table joint table for sample pair will be generated with all clonotypes below top 100 collapsed, as well as a stacked are plot 

```-p``` option turns on plotting

Those arguments are followed by two sample file names and output prefix ("out_pair")

### Tabular output

* "out_pair_summary.txt" holding general info on intersection: number of intersected clonotypes, correlation of clonotype frequencies within intersection, etc

* "out_pair_collapsed.txt" holding collapsed joint clonotype frequency table for two samples

* "out_pair_table.txt" holding full joint clonotype frequency table for two samples

### Graphical output

* "out_pair_scatter.pdf" with a scatterplot for intersected clonotypes and whole-sample marginal distributions. Note that both point size and marginal distributions are weighted by clonotype frequency

![scatter](http://i.imgur.com/nR3PiF4.png)

* "out_pair_difference.pdf" a stacked area plot visualizing difference between clonotype abundances in sample pair for top 100 clonotypes

![area](http://i.imgur.com/qkbXxOr.png)