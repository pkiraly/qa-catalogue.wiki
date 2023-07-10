This table summarizes which data (files and/or solr) each task of qa-catalogue takes as input and as output.

task | input | output 
---- | ------| -------
validate | `$MARC_DIR/$MASK` | ..
validate-sqlite | | 
completeness | | 
completeness-sqlite | | 
classifications | | 
authorities | | 
tt-completeness | | 
shelf-ready-completeness | | 
bl-classification | | 
serial-score | | 
format | | 
functional-analysis | | 
network-analysis | | 
pareto | | 
marc-history | | 
record-patterns | | 
prepare-solr | | 
index | | 
 | | 

In addition, most steps write to `$BASE_INPUT_DIR/_reports/`.