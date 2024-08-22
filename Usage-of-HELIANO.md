## Quick run
For quick run, you just need to feed HELIANO a genome assembly, and HELIANO will detect possible HLEs with default parameters. 
```
heliano -g genome.fa
```
## Set the distance between RepHel and terminal signals
## Limit the HLE insertion site
## Set the TIR identity for HLE2
## Select for LTS-RTS pairing strategy
## Quick search based on defined LTS and RTS seq
```
heliano -g wheat.genome.fa -is1 0 -is2 0 -o disdenovo_opt -ts pairlist.tbl --dis_denovo -n 20
```
This mode is very quick (< 10 mins, depends on your genome size)
# FAQ
