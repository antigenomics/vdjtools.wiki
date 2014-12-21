## Introduction

VDJtools is an open-source Java/Groovy-based framework designed to facilitate analysis of immune repertoire sequencing (RepSeq) data. VDJtools also provides visualization capabilities via R language.

During my experience with RepSeq data analysis I've found myself surrounded by an overwhelming number in-house scripts and was re-inventing the bicycle too many times. Therefore I've decided to organize those scripts that are (presumably) of most use into a library that could be easily maintained, distributed and executed.

The framework is currently capable of processing the output of the following TCR/Ig markup software:

* MiTCR
* MiGEC/CdrBlast
* IgBlastWrapper
* simple tab-delimited input also supported

![alt text](images/workflow.png)

## Usage examples

### Cross-analysis of RepSeq samples

* [Paired intersection](https://github.com/mikessh/vdjtools/wiki/Paired-intersection)

* [Batch paired intersection](https://github.com/mikessh/vdjtools/wiki/batch-paired-intersection)

* [Sequential intersection](https://github.com/mikessh/vdjtools/wiki/sequential-intersection)

* [Intersect/subtract a sample from sample collection](https://github.com/mikessh/vdjtools/wiki/apply-sample-as-filter)

* [Remove cross-sample contamiantion](https://github.com/mikessh/vdjtools/wiki/decontaminate)

### Analysis of hypermutations

* Building hypermutation graph

* Hypermutation statistics

### Analysis of sample diversity

* Lower bound diversity estimates

* Rarefaction

### Misc

* Basic statistics

* IMGT data processing







