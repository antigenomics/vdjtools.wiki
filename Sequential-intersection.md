## Sequential intersection

aka Repertoire time course. Samples are first sorted by their timing, only clonotypes seen in two consequent samples are reported. Clonotypes are intersected according to their CDR3 sequence and Variable segment allele

### Usage example

With metadata

```
java -cp vdjtools-1.0-SNAPSHOT.jar com.antigenomics.vdjtools.intersection.IntersectSequential \
-c 100 -S mitcr -a -p -m metadata.txt out
```

With file list

```
java -cp vdjtools-1.0-SNAPSHOT.jar com.antigenomics.vdjtools.intersection.IntersectSequential \
-c 100 -S mitcr -a -p -t [-10,-0.5,4,10] sample1.txt sample2.txt sample3.txt sample4.txt out_seq
```

### Arguments

```-S mitcr``` indicates input data format as MiTCR

```-m metadata.txt``` points to metadata table in tab-delimited format. See [metadata](https://github.com/mikessh/vdjtools/wiki/Metadata) section for details. The table should also contain a 'time' column.

```-t [t1,t2,t3,...]``` argument specifies time points in case no metadata is provided.

```-c 100``` indicates that top 100 clonotypes should be subject to additional analyzed. In this case a table joint table for top 100 clonotypes appearing in at least two sequential samples will be generated, as well as corresponding stack area plot. All clonotypes below top are 100 collapsed. 

```-a``` indicates that additional intersection of all-versus-all should be performed. In this case intersection heatmaps will be generated.

```-p``` option turns on plotting

Those arguments should be followed by at least three sample file names and output prefix ("out_seq") if ```-m``` is not specified, or output prefix only otherwise.

### Tabular output

* "out_seq_summary.txt" holding general info on intersection for i-th and i+1-th samples: number of intersected clonotypes, correlation of clonotype frequencies within intersection, etc

* "out_seq_summary_all.txt" same as above, but for all samples

* "out_seq_collapsed.txt" holding collapsed time course for clonotype frequency table, only clonotypes detected in two or more sequential samples are shown

* "out_seq_table.txt" holding full time course for clonotype frequency table, only clonotypes detected in two or more sequential samples are shown

### Graphical output

* "out_seq_stackplot.pdf" stack area plot that displays the dynamic of top 100 clonotypes. Useful to spot repertoire expansion/contraction following external stimuli. Clonotype labels are displayed at corresponding peak positions.

![stack](http://i.imgur.com/rXEGngj.png)

* "out_seq_heatcourse.pdf" a conventional heatmap (microarray style) of top 100 clonotypes. Rationale is that the stackplot could be sometimes misleading and difficult to interpret, e.g. when one is interested in behavior of individual clonotypes.

![stack](http://i.imgur.com/RNHh65a.png?1)

* "out_seq_simmap.pdf" a similarity map based on all-versus-all sample intersection. Samples are ordered according to their timing

![area](http://i.imgur.com/MGDRQwW.png)