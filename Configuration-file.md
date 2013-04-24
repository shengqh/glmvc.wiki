You can pre-define some program locations and parameter sets in the configuration file (rsmc.linux or rsmc.win)

```
<?xml version="1.0" encoding="utf-8"?>
<config>
  <program name="annovar" command="summarize_annovar.pl" defaultparameterset="">
    <parameterset name="hg19">
      <parameter name="verdbsnp" default="137" />
      <parameter name="ver1000g" default="1000g2012apr" />
      <parameter name="veresp" default="6500si" />
      <parameter name="genetype" default="refgene" />
      <parameter name="databasedir" default="/scratch/cqs/shengq1/references/annovar/humandb/" />
    </parameterset>
  </program>
  <program name="samtools" command="/home/shengq1/local/bin/samtools/samtools" defaultparameterset="" />
</config>
```

remember to change the annovar paramters and the samtools location to right one.