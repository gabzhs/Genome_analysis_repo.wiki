### Project plan based on paper 3 – Gabriel Hedman Slottner

The purpose of this project is to understand the effect of certain bacterioplankton on hypoxic environments and their similarity with other bacterioplankton as well as investigate whether previous understanding of similar lineages was affected by methodological flaws.


|Step|Software|Expected time|Planned deadline|Output|
|-------------|-------------|-------------|-------------|-------------|
|Quality check|FastQC|15 min|28/3 (?)|Information about data quality, showing what aspects are problematic|
|Trimming|Trimmomatic|3 hours|||
|Quality check|FastQC|15 min|||
|Assemble metagenome|Megahit|6 hours|||
|Perform binning|Metabat|<30 min|||
|Evaluate assembly|QUAST|45 min|||
|Evaluate binning|CheckM|2 hours|||
|Phylogenetic placement|PhyloPhlan|6 hours|||
|Functional annotation|Prokka|1 hour|||
|Differential expression|HTseq|Unknown|Early May (3/5?)||

I will try to have the analyses done by early May at the latest. Expected bottlenecks are metagenome assembly and phylogenetic placement due to long processing times.

The raw data takes up a total of around 8 Gb and consists of DNA and RNA sequences generated with Illumina in fastQ format. Trimming will generate higher quality sequences in the same format. 


I will organize the data by processing step, run, and origin data. With folders for the different steps in the process, each containing subfolders for the different datasets. These folders may have subfolders if multiple runs are needed, which they probably will.