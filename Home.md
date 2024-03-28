### Project plan based on paper 3 – Gabriel Hedman Slottner

The purpose of this project is to understand the effect of certain bacterioplankton on hypoxic environments and their similarity with other bacterioplankton as well as investigate whether previous understanding of similar lineages was affected by methodological flaws.


|Step|Software|Expected time|Planned deadline|
|-------------|-------------|-------------|-------------|
|Quality check|FastQC|15 min|28/3|
|Trimming|Trimmomatic|||
|Quality check|FastQC|15 min||
|Assemble metagenome|Megahit|6 hours||
|Perform binning|Metabat|<30 min||
|Evaluate assembly|QUAST|45 min||
|Evaluate binning|CheckM|2 hours||
|Phylogenetic placement|PhyloPhlan|6 hours||
|Functional annotation|Prokka|1 hour||
|Differential expression|Deseq2|Unknown, probably a few minutes||

Expected bottlenecks are metagenome assembly and phylogenetic placement due to long processing times.