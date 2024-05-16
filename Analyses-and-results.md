### Quality check
Pre trimming:
I performed the quality check using the program FastQC. I ran the program on all sequences, with separate scripts for DNA and RNA. The DNA sequences were provided in trimmed form and had high overall quality with no overrepresented sequences, meaning that no further trimming was necessary. The RNA sequences had poor quality on most metrics, including many leftover adapter sequences. With this in mind I decided to trim the RNA.

Post trimming:
After trimming, I performed another quality check on the RNA. The quality on all metrics was improved, and almost all adapter sequences were removed. The quality was good enough that no further trimming was necessary.

### 