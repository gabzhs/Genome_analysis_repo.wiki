### Sequence quality check
Pre trimming:
The quality check was performed using the program FastQC. The program was run on all sequences, with separate scripts for DNA and RNA. The DNA sequences were provided in trimmed form and had high overall quality with no overrepresented sequences, meaning that no further trimming was necessary. The RNA sequences had poor quality on most metrics, including many leftover adapter sequences. Considering this, the RNA was trimmed.

Post trimming:
After trimming, another quality check was performed on the RNA. The quality on all metrics was improved, and almost all adapter sequences were removed. The quality was good enough that no further trimming was necessary.

### Trimming
The RNA was trimmed using the program trimmomatic and these settings: ILLUMINACLIP:$TRIMMOMATIC_ROOT/adapters/TruSeq3-PE.fa:2:30:10 SLIDINGWINDOW:4:30. This removed adapter sequences and used a sliding window evaluation with a width of 4 nucleotides and a quality threshold of 30. The adapters are important to remove, and they were put first as having them after another method can cause issues with identifying them.

### Metagenome assembly
The program megahit was used to assemble the metagenome, and these settings: --kmin-1pass --k-min 59 --k-max 99 --k-step 10. --kmin-1pass reduces memory usage to avoid crashing. The other settings determine the kmer size.

### Assembly evaluation
The assembly evaluation, which was performed with metaquast, showed that most contigs could not be aligned to a reference genome. The amount of the reference genomes that was aligned to contigs was around 0.153%. There was also an N50 value of 1362 bp. The low quality of these measurements is somewhat discouraging. Considering the limits of the data and the scope of the project, however, this is not entirely unexpected, and further steps will need to account for this.

### Binning
Bins were made from the final contigs of the assembly using the program metabat. This groups the reads together by alignment in predicted groups. Standard settings were used.

### Binning evaluation
The bins were evalueted using the program checkM. To select which bins were of high enough quality to continue with, a standard for medium quality bins of completeness ≥ 50% and contamination ≤ 10% was used. This gave a list of 11 bins predicted to be bacterial and 1 predicted to be archaeal. Of these 12 bins, 3 of the best, 23, 25, and 31, which were all bacterial, where selected to continue further analysis.

### Functional annotation
The program prokka was used to annotate the bins with predicted gene functions. Many of the predicted proteins are only designated "hypothetical protein", meaning that they are not similar to any known protein, only that the sequence indicates the possible presence of a coding gene.

### Expression analysis
Using the program htseq-count, with the settings "-i ID", "-t CDS", "--stranded=no", "--format bam", and "--order pos", the expression of the RNA transcripts were counted in both locations. 
![image](https://github.com/user-attachments/assets/08e039e8-948e-48a4-8097-20156c4dc556)
Figure 1: Shows number of counted reads from bin 23 in the oxic environment, in blue, compared to the hypoxic environment, in orange.

As can be seen in figure 1, the level of expression for most genes is higher in the hypoxic environment, except for one gene. This increase in expression holds for the other 2 of the 3 final bins, see figures 2 and 3.

![image](https://github.com/user-attachments/assets/ed443c13-52f1-4344-b974-8cc7c4e544e8)
Figure 2: Shows number of counted reads from bin 25 in the oxic environment, in blue, compared to the hypoxic environment, in orange.

![image](https://github.com/user-attachments/assets/696c0149-86ae-40eb-a95b-38c62b1141c7)
Figure e: Shows number of counted reads from bin 31 in the oxic environment, in blue, compared to the hypoxic environment, in orange.

### Phylogenetic placement
The program phylophlan was to predict a phylogenetic placement of the bins. This prediction was run for all 12 bins of decent quality from the evaluation with the SGB.Jan21 database. The three bins that were selected for further analysis did not match anything in the database, but bin 31 was close to an SGB that was not present in the database.