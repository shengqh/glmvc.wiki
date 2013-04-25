1. [mono] (http://www.mono-project.com/) for running program on linux

1. [samtools] (http://samtools.sourceforge.net/) for pileup

1. [R] (http://www.r-project.org/) for filter, brglm and elrm packages installed

1. [annovar] (http://www.openbioinformatics.org/annovar/) for annotation
    in order to use annovar summarize_annovar.pl, you can download required databases using following scripts:
```
#assume that you have already put annovar directory into your path
mkdir humandb
annotate_variation.pl -buildver hg19 -downdb gene humandb/
annotate_variation.pl -buildver hg19 -downdb segdup humandb/
annotate_variation.pl -buildver hg19 -downdb 1000g2012apr humandb/
annotate_variation.pl -buildver hg19 -downdb snp137 humandb/
annotate_variation.pl -downdb -webfrom annovar -buildver hg19 avsift humandb/
annotate_variation.pl -downdb -webfrom annovar -buildver hg19 ljb_all humandb/
annotate_variation.pl -downdb -webfrom annovar -buildver hg19 esp6500si_all humandb/
cd humandb
wget ftp://hgdownload.cse.ucsc.edu/goldenPath/hg19/database/phastConsElements46way.txt.gz
gunzip phastConsElements46way.txt.gz
mv phastConsElements46way.txt hg19_phastConsElements46way.txt
cd ..
```
