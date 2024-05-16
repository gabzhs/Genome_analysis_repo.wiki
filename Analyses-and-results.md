### Sequence quality check
Pre trimming:
I performed the quality check using the program FastQC. I ran the program on all sequences, with separate scripts for DNA and RNA. The DNA sequences were provided in trimmed form and had high overall quality with no overrepresented sequences, meaning that no further trimming was necessary. The RNA sequences had poor quality on most metrics, including many leftover adapter sequences. With this in mind I decided to trim the RNA.

Post trimming:
After trimming, I performed another quality check on the RNA. The quality on all metrics was improved, and almost all adapter sequences were removed. The quality was good enough that no further trimming was necessary.

### Trimming
I trimmed the RNA using the program trimmomatic and these settings: ILLUMINACLIP:$TRIMMOMATIC_ROOT/adapters/TruSeq3-PE.fa:2:30:10 SLIDINGWINDOW:4:30. This removed adapter sequences and used a sliding window evaluation with a width of 4 nucleotides and a quality threshold of 30. The adapters are important to remove, and I put them first as having them after another method can cause issues with identifying them.

### Metagenome assembly
I used the program megahit to assemble the metagenome and these settings: --kmin-1pass --k-min 59 --k-max 99 --k-step 10. --kmin-1pass reduces memory usage to avoid crashing. The other settings determine the kmer size.

### Assembly evaluation
The assembly evaluation, which I performed with metaquast, showed