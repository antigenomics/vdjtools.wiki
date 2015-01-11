## Annotation

### ScanDatabase

Annotates a set of samples using immune receptor database based on V-(D)-J junction matching. By default uses [VDJdb](https://github.com/mikessh/vdjdb), which contains CDR3 sequences, Variable and Joining segments of known specificity obtained using literature mining. This routine supports user-provided databases and allows flexible filtering of results based on database fields. The output of ScanDatabase includes both detailed (clonotype-wise) annotation of samples and summary statistics. Only amino-acid CDR3 sequences are used in database querying.

**Command line usage**

```
java -Xmx4G -jar vdjtools.jar ScanDatabase \
[options] [sample1.txt sample2.txt ... if -m is not specified] output_prefix
```

**Parameters**

|Shorthand | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Long&nbsp;name&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Argument | Description
|:-----------:|:-----------:|:----------:|------------
|`-S`|`--software`|string|Input format. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
|`-m`|`--metadata`|path|Path to metadata file. See [Common parameters](https://github.com/mikessh/vdjtools/wiki/Modules#common-parameters)
|`-D`|`--database`|path|Path to an external database file. Will use built-in VDJdb if not specified.
|`-d`|`--details`||Will provide a detailed output for each sample with annotated clonotype matches
|`-f`|`--fuzzy`||Will query database allowing at most 2 substitutions, 1 deletion and 1 insertion but no more than 2 mismatches simultaneously. If not set, only exact matches will be reported
||`--filter`|`expression`|Logical filter on database columns. Supports Regex, .contains(), .startsWith(), etc. Database field names should be surrounded with `__` and will be substituted during execution. For example `"__origin__=~/EBV/"`
||`--v-match`||V segment must to match
||`--j-match`||J segment must to match
|`-h`|`--help`||Display help message

**Tabular output**

A summary table suffixed `annot.[database name].summary.txt` is generated. First header line marked with `##FILTER` contains filtering expression that was used. The table contains the following columns:


|Column|Description
|------|-----------
|sample_id|Sample unique identifier
|...|Sample metadata columns. See [Metadata](https://github.com/mikessh/vdjtools/wiki/Input#metadata) section
|diversity|Number of clonotypes in sample
|match_size|Number of matches between sample and database. In case `--fuzzy` mode is on, all matches will be counted. E.g. if clonotype `a` in the sample matches clonotypes `A` and `B` in the database and clonotype `b` in the sample matches clonotype B the value in this column will be 3. 
|sample_diversity_in_matches|Number of unique clonotypes in the sample that matched clonotypes from the database
|db_diversity_in_matches|Number of unique clonotypes in the database that matched clonotypes from the sample
|sample_freq_in_matches|Overall frequency of unique clonotypes in the sample that matched clonotypes from the database
|mean_matched_clone_size|Geometric mean of frequency of unique clonotypes in the sample that matched clonotypes from the database

Detailed database query results will be also reported for each sample if `-d` is specified. Those tables are suffixed `annot.[database name].[sample id].txt` and contain the following columns.


|Column|Description
|------|-----------
|score|CDR3 sequence alignment score
|query_cdr3aa|Query CDR3 amino acid sequence
|query_v|Query Variable segment
|query_j|Query Joining segment
|subject_cdr3aa|Subject CDR3 amino acid sequence
|subject_v|Subject Variable segment
|subject_j|Subject Joining segment
|v_match|`true` if Variable segments of query and subject clonotypes match
|j_match|`true` if Joining segments of query and subject clonotypes match
|mismatches|Comma-separated list of query->subject mismatches
|...|Database fields corresponding to subject clonotype

**Graphical output**

none