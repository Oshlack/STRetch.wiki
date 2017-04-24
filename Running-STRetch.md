Run the appropriate pipeline (exome or WGS) using bpipe:

```bpipe run STRetch/pipelines/STRetch_exome_pipeline_meerkat.groovy sample_L001_R1.fastq.gz sample_L001_R2.fastq.gz```

All reads are assumed to be paired end with filenames ending in
`_R1.fastq.gz` and `_R2.fastq.gz`.
Multiple samples can be run in the same command and will be processed in
parallel and their STR variation compared to find outliers. For example:

```bpipe run STRetch/pipelines/STRetch_exome_pipeline_meerkat.groovy sample1_L001_R1.fastq.gz sample1_L001_R2.fastq.gz sample2_L001_R1.fastq.gz sample2_L001_R2.fastq.gz sample3_L001_R1.fastq.gz sample3_L001_R2.fastq.gz ...```

Note: for exome samples, the exome target region must be set in the
pipeline_config and is assumed to be the same for all samples.

### Sample data

To quickly try out STRetch, you can
[download some simulated reads](https://figshare.com/s/cc7347f4637d9a7fe22d)
from samples with STR expansions in the SCA8 STR locus.

You will need to edit pipeline_config.groovy to use the provided target bed file:
```
EXOME_TARGET="SCA8_region.bed"
```

Sample command to run:
```
$ bpipe run path/to/STRetch/pipelines/STRetch_exome_pipeline.groovy *.fastq.gz
```