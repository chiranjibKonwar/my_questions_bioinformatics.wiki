***
blastn -query /home/chiranjib/Desktop_till_Aug1/Programming/RiboCensus/output/combined/cluster/combined.V6.fasta -db /home/chiranjib/Desktop_till_Aug1/Programming/RiboCensus/ribo-databases/formatted/SILVA_128_SSURef_tax_silva -outfmt 6 -out output2.txt
***
**HOW TO INTERPRET BLAST RESULTS?**

http://www.metagenomics.wiki/

http://www.metagenomics.wiki/tools/blast/blastn-output-format-6

https://www.biostars.org/p/88944/

http://www.drive5.com/usearch/manual/blast6out.html
***
***
blastn -query /home/chiranjib/Desktop/RiboCensus/output/combined/cluster/query1.fasta -db /home/chiranjib/Desktop/RiboCensus/ribo-databases/formatted/SILVA_128_SSURef_tax_silva -outfmt 6 -num_alignments 4 -out output8.txt
***
blastn -query /home/chiranjib/Desktop/RiboCensus/output/combined/cluster/query1.fasta -db /home/chiranjib/Desktop/RiboCensus/ribo-databases/formatted/SILVA_128_SSURef_tax_silva -outfmt 6 -out output3.txt
***
**IMPORTANT THINGS TO KNOW:**

Observations: If the **gap penalty** is too large, gaps are avoided and the sequences can not be properly
aligned. If the **gap penalty** is too low, gaps are inserted everywhere to prevent mismatches. This does not
produce any informative alignement. The "best" alignment is obtained for an intermediary **gap penalty**.
Remark: The scores of these different alignments can not be compared (neither used to select the best
alignment) because their scale depends on the **gap penalty**.
***
***
***
***
***
***
***
***
***
***
***
***
***
***
***
***
***
***
***

