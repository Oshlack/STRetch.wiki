## Making your own reference data

Example using hg38

### Create a BED file specifying all STRs in the reference genome

Download the Tandem Repeats Finder annotation of the reference genome from UCSC:  
[http://hgdownload.cse.ucsc.edu/goldenPath/hg38/database/](http://hgdownload.cse.ucsc.edu/goldenPath/hg38/database/)  
File name: `hg38.simpleRepeat.txt.gz`

Filter to only repeat units of 6bp or less, then extract columns required to create a bed file:  
`gzip -dc hg38.simpleRepeat.txt.gz | awk '($6 <= 6)' | awk -v OFS='\t' '{print $2,$3,$4,$17,$7}' > hg38.simpleRepeat_period1-6.bed`

Remove duplicate lines (lines where two different repeat units are annotated at the same locus):  
`Rscript STRetch/scripts/dedupSTRannotation.R -i hg38.simpleRepeat_period1-6.bed -o hg38.simpleRepeat_period1-6.dedup.bed`

Sort:  
`bedtools sort -i hg38.simpleRepeat_period1-6.dedup.bed > hg38.simpleRepeat_period1-6.dedup.sorted.bed`
