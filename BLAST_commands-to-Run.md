***
**Run BLAST locally using python:**
https://krother.gitbooks.io/biopython-tutorial/BLAST.html
***
blastn -query /home/chiranjib/Desktop_till_Aug1/Programming/RiboCensus/output/combined/cluster/combined.V6.fasta -db /home/chiranjib/Desktop_till_Aug1/Programming/RiboCensus/ribo-databases/formatted/SILVA_128_SSURef_tax_silva -outfmt 6 -out output2.txt
***
**HOW TO INTERPRET BLAST RESULTS?**

http://www.metagenomics.wiki/

http://www.metagenomics.wiki/tools/blast/blastn-output-format-6

https://www.biostars.org/p/88944/

http://www.drive5.com/usearch/manual/blast6out.html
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
**blastn -query FASTAFILE -db DBNAME -outfmt '7 std qframe sframe'**
will give you tabular output with comments (7) with the "standard" 12 columns
and the additional two columns qframe and sframe.

**BLAST -outfmt 7 format specifiers**
Options 6, 7, and 10 can be additionally configured to produce
a custom format specified by space delimited format specifiers.
The supported format specifiers are:

 
        qseqid means Query Seq-id
           qgi means Query GI
          qacc means Query accesion
       qaccver means Query accesion.version
          qlen means Query sequence length
        sseqid means Subject Seq-id
     sallseqid means All subject Seq-id(s), separated by a ';'
           sgi means Subject GI
        sallgi means All subject GIs
          sacc means Subject accession
       saccver means Subject accession.version
       sallacc means All subject accessions
          slen means Subject sequence length
        qstart means Start of alignment in query
          qend means End of alignment in query
        sstart means Start of alignment in subject
          send means End of alignment in subject
          qseq means Aligned part of query sequence
          sseq means Aligned part of subject sequence
        evalue means Expect value
      bitscore means Bit score
         score means Raw score
        length means Alignment length
        pident means Percentage of identical matches
        nident means Number of identical matches
      mismatch means Number of mismatches
      positive means Number of positive-scoring matches
       gapopen means Number of gap openings
          gaps means Total number of gaps
          ppos means Percentage of positive-scoring matches
        frames means Query and subject frames separated by a '/'
        qframe means Query frame
        sframe means Subject frame
          btop means Blast traceback operations (BTOP)
   When not provided, the default value is:
   'qseqid sseqid pident length mismatch gapopen qstart qend sstart send
   evalue bitscore', which is equivalent to the keyword 'std'
   Default = `0'

***
 **blastn [-h]**


        [-help]
        [-import_search_strategy filename]
        [-export_search_strategy filename] 
        [-task task_name]
        [-db database_name]
        [-dbsize num_letters] 
        [-gilist filename] 
        [-seqidlist filename]
        [-negative_gilist filename]
        [-entrez_query entrez_query]
        [-db_soft_mask filtering_algorithm]
        [-db_hard_mask filtering_algorithm]
        [-subject subject_input_file]
        [-subject_loc range]
        [-query input_file]
        [-out output_file] 
        [-evalue evalue]
        [-word_size int_value]
        [-gapopen open_penalty]
        [-gapextend extend_penalty]
        [-perc_identity float_value]
        [-qcov_hsp_perc float_value]
        [-max_hsps int_value]
        [-xdrop_ungap float_value]
        [-xdrop_gap float_value]
        [-xdrop_gap_final float_value]
        [-searchsp int_value]
        [-sum_stats bool_value]
        [-penalty penalty]
        [-reward reward]
        [-no_greedy]
        [-min_raw_gapped_score int_value]
        [-template_type type]
        [-template_length int_value]
        [-dust DUST_options]
        [-filtering_db filtering_database]
        [-window_masker_taxid window_masker_taxid]
        [-window_masker_db window_masker_db]
        [-soft_masking soft_masking]
        [-ungapped] 
        [-culling_limit int_value]
        [-best_hit_overhang float_value]
        [-best_hit_score_edge float_value]
        [-window_size int_value]
        [-off_diagonal_range int_value]
        [-use_index boolean]
        [-index_name string]
        [-lcase_masking] 
        [-query_loc range] 
        [-strand strand]
        [-parse_deflines]
        [-outfmt format] 
        [-show_gis]
        [-num_descriptions int_value]
        [-num_alignments int_value]
        [-line_length line_length]
        [-html]
        [-max_target_seqs num_sequences]
        [-num_threads int_value]
        [-remote]
        [-version]

***
**Note: There is a difference in e-value depending on whether you use -db or -subject.**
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

