## Analysis modules

VDJtools software package contains a comprehensive set of immune repertoire post-analysis routines, which are subdivided into several analysis modules. This section provides command line usage syntax and parameter descriptions for each of the routines, as well as output example and description.

## Common parameters

There are several parameters that are commonly used among analysis routines:

|Short name | Long name | Argument | Description
|-----------|-----------|----------|------------
|`-S`|`--software`|string|Software used to process RepSeq data. Currently supported: `mitcr`,`migec`,`igblast` and `simple`. See [Formats](https://github.com/mikessh/vdjtools/wiki/Input#formats) section
|`-m`|`--metadata`|path|Path to metadata file. See [Metadata](https://github.com/mikessh/vdjtools/wiki/Input#metadata) section
|plotting|||
|`-p`|`--plot`||Enable plotting for routines that supports it. See [this](https://github.com/mikessh/vdjtools/wiki/Installation#plotting-routines) section.

described above