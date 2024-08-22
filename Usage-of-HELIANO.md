## Quick run
For quick run, you just need to feed HELIANO a genome assembly, and HELIANO will detect possible HLEs with default parameters. 
```
heliano -g genome.fa
```
## Set the distance between RepHel and terminal signals
## Limit the HLE insertion site
## Set the TIR identity for HLE2
## Select for LTS-RTS pairing strategy
## Prediction based on known LTS and RTS seqs
If you are working on certain HLE families whose LTS and RTS sequences are known, you can try the parameter **-ts** and **--dis_denovo** which can save you much time. Because in this case, HELIANO will specifically search for insertions of this family. One of the application scenario is to search for certain HLE families in several close-related species.
```
heliano -g genome1.fa -is1 0 -is2 0 -o disdenovo_opt1 -ts pairlist.tbl --dis_denovo -n 20
heliano -g genome2.fa -is1 0 -is2 0 -o disdenovo_opt2 -ts pairlist.tbl --dis_denovo -n 20
...
```
The pairlist.tbl is a tab-delimited text file having five columns.
Column1: HLE type (HLE1/HLE2/HLE1_or_HLE2/HLE2_or_HLE1).
Column2: LTS name (The format should be HLEtype_left_id)
Column3: LTS sequence (30 nt left terminal sequence)
Column4: RTS name (The format should be HLEtype_right_id)
Column5: RTS sequence (30 nt right terminal sequence)
Example:
```
HLE1    HLE1_left_1     TCCTTTATATCATTTTATTATGAATTTAAC  HLE1_right_1    TACCCGCGATGTTCGCGGGTGATAGCCTAG
HLE2	HLE2_left_1	CAGTCCGAAGGACTTTTATTACGACGATAA	HLE2_right_1	TTATGTCATAGAGATACATCCTTCGGACTG
```
# FAQ
