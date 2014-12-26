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

### Formats

VDJtools supports 