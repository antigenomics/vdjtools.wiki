## Command line usage

General way to execute VDJtools [routines](https://github.com/mikessh/vdjtools/wiki/Modules) would be the following,

```
java -Xmx16G -jar vdjtools.jar RoutineName [arguments] -S software -m metadata.txt output/prefix
```

Here ```-S software``` argument specifies the input [format](https://github.com/mikessh/vdjtools/wiki/Formats) type.

The ```-m metadata.txt``` specifies [metadata](https://github.com/mikessh/vdjtools/wiki/Metadata) file containing relative sample paths, sample names and any other information that could be used later.

Alternatively, ```-m``` argument could be substituted with a space-separated list of files, e.g.

```
java -Xmx16G -jar vdjtools.jar RoutineName -S software sample1.txt[.gz] sample2.txt[.gz] ... output/prefix
```

Whether not explicitly used (such as in *BatchIntersectPairPlot* routine) and applicable, plotting is turned on with ```-p``` argument.

Output prefix could be either an output directory name (if ended with ```/```) or an output file prefix, which would be appended with an intuitive suffix and extension.

**Note on memory usage:**
> Some routines could be memory demanding, especially when running sample intersection routines with many large (~1,000,000 clonotypes) datasets. In this case Java Virtual Machine (JVM) could drop with ```java.lang.OutOfMemoryError: Java heap space``` exception. The memory limit for JVM is set manually using ```-Xmx?G``` parameter. Setting this parameter to 20-60Gb of memory should be enough for most purposes, e.g. 100 samples with 500,000 clonotypes on average.

***

## Usage examples

There are several data bundles and shell scripts that cover most of VDJtools usage scenarios. Those contain a folder with clonotype abundance tables, a metadata file and a shell script ```run.sh``` that contains a line-by-line execution of various VDJtools routines. The user should modify the shell script to ensure that ```$VDJTOOLS``` variable points to executable JAR file.

### Aging

[[/images/age-logo.jpg]]

[[/images/age-vusage.png]]

A lite version of this bundle is provided in VDJtools repository [here](https://github.com/mikessh/vdjtools/tree/master/examples).

### HSCT

[[/images/hsct-logo.jpg]]

Hematopoietic stem cell transfer is a great model for clonotype tracking

[[/images/hsct-stackplot.png]]

### MS

[[/images/ms-logo.jpg]]

A usage example involving multiple sclerosis study will be here when the VDJtools paper is published :)