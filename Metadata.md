## Metadata file specification

Below is the basic format for sample metadata specification used in by VDJtools various cross-analysis utils

| #file_name   | sample_id | col_name | ...
|--------------|-----------|----------|----
| sample_1.txt | sample_1  | 1        | ...
| sample_2.txt | sample_2  | 1        | ...
| sample_3.txt | sample_3  | 2        | ...
| sample_4.txt | sample_4  | 3        | ...
| ...          | ...       | ...      | ...

The rules are:

* Metadata file should contain a tab-delimited table

* Header is mandatory, first two columns should be named **file_name** and **sample_id**. Names of the remaining columns will be later used to specify metadata variable name

* First two columns should contain file name (absolute path or relative path to directory from where VDJtools is called) and sample id respectively. Sample IDs should be unique 

* Columns after **sample_id** are treated as metadata entries, they are appended to various output tables. There are also several cases when info from metadata is used during execution:

    > The **time** column is used to specify time points in sequential intersection