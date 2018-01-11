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
pip install --upgrade --force-reinstall  pysam
rm bin/samtools 
cd bin
ln -s ../bwa.kit/samtools
```

## Empty intermediate files when starting from a bam

Check that that the reference genome used to generate your bam matches up with the bed file you pass to STRetch. For example are chromosomes labelled "chr1" or just "1"?


