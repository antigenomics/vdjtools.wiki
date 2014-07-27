## Paired intersection of sample batch

```
java -cp vdjtools-1.0-SNAPSHOT.jar com.antigenomics.vdjtools.intersection.BatchIntersectPair \
-S mitcr test_metadata.txt test_batch
```

-S mitcr indicates input data format as MiTCR

The option is followed by metadata filename, of the follwing structure

-----------|-----------|-------|----
#file_name | sample_id | group | ...
-----------|-----------|-------|----
sample1.txt| sample1   | A     | ...
sample2.txt| sample2   | A     | ...
sample3.txt| sample3   | B     | ...
sample4.txt| sample4   | B     | ...

columns after sample_id are treated as metadata entries, they are appended to input and could be used further

