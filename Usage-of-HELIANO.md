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
If you are working on certain HLE families whose LTS and RTS sequences are known, you can try the parameter **'-ts' **and **'--dis_denovo'**which can save you much time. Because in this case, HELIANO will specifically search for insertions of this family. One of the application scenario is to search for certain HLE families in several close-related species.
```
heliano -g wheat.genome.fa -is1 0 -is2 0 -o disdenovo_opt -ts pairlist.tbl --dis_denovo -n 20
```
The pairlist.tbl file 
# FAQ
