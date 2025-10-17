# convert-fastq-to-.gbff
Here is a three-step way to convert your .fastq files into .gbff files without corrrupting the file contents, this is especially for data related to bacterial genome.




**Assembly with SPAdes:**
spades.py --12 NGS200_R1.fastp.fastq.gz -o spades_output



**Annotation with Prokka:**
prokka spades_output/contigs.fasta --outdir prokka_output --prefix NGS200



**Rename GenBank File:**
mv prokka_output/NGS200.gbk prokka_output/NGS200.gbff
