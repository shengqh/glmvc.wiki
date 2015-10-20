#GLMVC: Bias Reduction General Linear Model Based Somatic Mutation Detection from Both DNA and RNA Sequencing Data.

Somatic mutations play a key role in tumor formation. Traditionally, somatic mutations are detected by examining DNA sequence. The maturity of next generation sequencing has allowed researchers to screen for somatic mutations in the entire exome or genome. With the successful replacement of microarray as the primary tool for gene expression profiling by RNAseq technology, large quantities of RNAseq data have been accumulated and made publically available. Increasingly, researchers are more interested in identifying somatic mutations through RNAseq data. Thus far, RNAseq data has been used in two ways for somatic mutation: discovery and validation. A robust somatic mutation caller/validator that works specifically with RNAseq data will significantly contribute to biomedical research. With this motivation, we developed a somatic mutation caller GLMVC based on a bias reduction in binomial-response generalized linear model (brglm) with several special considerations for the unique characteristics of RNAseq data. GLMVC has two primary functionalities: somatic mutation detection based on tumor-normal paired sequencing data, and validation of somatic mutation from additional sequencing data. Through unbiased comparison with two of the most popular somatic mutation callers, MuTect and Varscan 2, GLMVC performed equally or better for somatic mutation detection using the exome sequencing or RNAseq data. Furthermore, we evaluated the practicability of the somatic mutation discovery and validation of RNAseq data and found that in practice, somatic mutations can be identified with RNAseq data, but the high false positive rate makes it an inferior source to exome sequencing data. However, RNAseq is an excellent source for the validation of somatic mutations identified from exome sequencing data.

[Build from source](https://github.com/shengqh/glmvc/wiki/Build-from-source)

[Download binary file](https://github.com/shengqh/glmvc/releases)

[Requirement](https://github.com/shengqh/glmvc/wiki/Requirement)

[Configuration file](https://github.com/shengqh/glmvc/wiki/Configuration-file)

[Usage](https://github.com/shengqh/glmvc/wiki/Usage)
