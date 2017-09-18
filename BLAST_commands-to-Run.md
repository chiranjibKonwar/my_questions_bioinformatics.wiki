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

**P-value: Probability that an event occurs by chance.**
In the context of sequence alignments, the P-value associated to a score S is the
probability to obtain by chance a score x at least equal to S:
P-val (S) = P(x ≥ S)

**E-value (Expectation value): correction of the p-value for multiple testing.**
In the context of database searches, the E-value (associated to a score S) is the number of
distinct alignments, with a score equivalent to or better than S, that are expected to occur in
a database search by chance. The lower the E value, the more significant the score is.

**E-val (S) = P-val (S) * N where N is the size of the search space**
(N = n*m where n is the length of the query sequence and m is
the length of the database).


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

