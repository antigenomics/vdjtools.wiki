## Input

Raw reads with mapped V-(D)-J junctions should assembled into clonotypes by the RepSeq processing software prior to post-analysis using VDJtools. VDJtools supports input files in form of tab-delimited clonotype abundance tables. To fully characterize a **clonotype**, the following fields are required:

* Variable (*V*) segment name

* Diversity (*D*) segment name for some of the receptor chains (TRB, TRD and IGH)

* Joining (*J*) segment name

* Complementarity determining region 3 nucleotide sequence (*CDR3nt*)

* CDR3 amino acid sequence (*CDR3aa*)

   * In case of non-coding nucleotide sequences, the convention is to translate both starting from V segment and backwards from J segment up to the CDR3 mid point, producing sequence like ```CASSLAgg?TNEKFF``` where ```gg?``` marks the incomplete codon (MiGEC). This could also be replaced by ```~``` symbol (MiTCR).

Clonotype **abundance** data is provided in the following fields:

* *Count*: number of reads or cDNA/DNA molecules in case [UMIs](https://github.com/mikessh/migec#migec-molecular-identifier-group-based-error-correction-pipeline) are used.

* *Frequency*: the share of clonotype in the sample. While seemingly redundant, this property is left for compatibility with cases when the sample represents a subset of another one, e.g. clonotypes from PBMCs filtered by intersection with lymph node clonotypes.

The following fields are optional, but are used for computing various statistics and visualization:

* *Vend*, *Dstart*, *Dend* and *Jstart* - marking V, D and J segment boundaries within CDR3 nucleotide sequence

### Formats

VDJtools currently supports for output types with the following table layouts:

#### MiTCR

Output from [MiTCR](mitcr.milaboratory.com) can be used without any pre-processing. The table should be started by **two header lines** (default MiTCR output stores processing options and version in the first line), which are skipped by VDJtools. Clonotypes are then listed one at a line. Fields marked as &lt;unused&gt; are skipped by VDJtools but are necessary for correct table layout.

Table example:

|column1|column2|column3                   
|-------|-------|--------------------------
|count  | freq  |CDR3nt                    
| 84    |0.0084 |TGCGCCAGCAG...GAGCTGTTTTTT

|column4       |column5       |column6         |column7          
|--------------|--------------|----------------|--------------   
|&lt;unused&gt;|&lt;unused&gt;|CDR3aa          |&lt;unused&gt;    
|.             |.             |CASSQEGTGYSGELFF|.   

|column8|column9       |column10|column11      |column12
|-------|--------------|--------|--------------|-------
|V      |&lt;unused&gt;|J       |&lt;unused&gt;|D
|TRBV4-1|.             |TRBJ2-2 |.             |TRBD1

|column13|column14|column15|column16
|--------|--------|--------|--------
|Vend    |Dstart  |Dend    |Jstart
|16      |18      |26      |31


 