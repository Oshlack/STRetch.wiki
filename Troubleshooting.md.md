# Troubleshooting

## Samtools / libbz2 Errors

If you get errors like this:

```
ImportError: libbz2.so.1.0: cannot open shared object file: No such file or directory
```

Try switching from the Conda provided samtools to the one installed by pip:

```bash
cd tools
source ./miniconda/bin/activate STR
conda remove pysam
pip install pysam
rm bin/samtools 
cd bin
ln -s ../miniconda/envs/STR/bin/samtools
```

## Bedtools Errors

If you see errors like this:

```
Traceback (most recent call last):
  File "/home/simon.sadedin/work/STRetch/scripts/identify_locus.py", line 10, in <module>
    import pybedtools as bt
ImportError: No module named 'pybedtools'
```

Switching to pybedtools provided by pip may resolve your issue:

```
cd tools
source ./miniconda/bin/activate STR
conda remove bedtools
pip install pybedtools
```


