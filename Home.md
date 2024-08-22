Welcome to the heliano (v1.2.0) wiki!
# Quick run
For quick run, you just need to feed HELIANO a genome assembly: 
```
heliano -g genome.fa
```
HELIANO will detect possible HLEs with default parameters.
# Play with parameters
```
optional arguments:
  -h, --help            show this help message and exit
  -g GENOME, --genome GENOME
                        The genome file in fasta format.
  -w WINDOW, --window WINDOW
                        To check terminal signals within a given window bp upstream and downstream of ORF ends, default is 10 kb.
  -dm DISTANCE_DOMAIN, --distance_domain DISTANCE_DOMAIN
                        The distance between HUH and Helicase domain, default is 2500.
  -dn DISTANCE_TS, --distance_ts DISTANCE_TS
                        The maximum distance between LTS and RTS. If not specified, HELIANO will set it as two times window size plus the maximum ORF length.
  -pt {0,1}, --pair_helitron {0,1}
                        For HLE1, its 5' and 3' terminal signal pairs should come from the same autonomous helitorn or not. 0: no, 1: yes. default yes.
  -is1 {0,1}, --IS1 {0,1}
                        Set the insertion site of autonomous HLE1 as A and T. 0: no, 1: yes. default yes.
  -is2 {0,1}, --IS2 {0,1}
                        Set the insertion site of autonomous HLE2 as T and T. 0: no, 1: yes. default yes.
  -sim_tir {100,90,80}, --simtir {100,90,80}
                        Set the simarity between short inverted repeats(TIRs) of HLE2. Default 100.
  -p PVALUE, --pvalue PVALUE
                        The p-value for fisher's exact test. default is 1e-5.
  -s SCORE, --score SCORE
                        The minimum bitscore of blastn for searching for homologous sequences of terminal signals. From 30 to 55, default is 32.
  --nearest             If you use this parameter, you will use the reciprocal-nearest LTS-RTS pairs as final candidates. By default, HELIANO will try to use the reciprocal-farthest pairs.
  -ts TERMINAL_SEQUENCE, --terminal_sequence TERMINAL_SEQUENCE
                        The terminal sequence file. You can find it in the output of previous run (named as pairlist.tbl).
  --dis_denovo          If you use this parameter, you refuse to search for LTS/RTS de novo, instead you will only use the LTS/RTS information described in the terminal sequence file.
  --multi_ts            To allow an auto HLE to have multiple terminal sequences. If you enable this, you might find nonauto HLEs coming from the same auto HLE have different terminal sequences.
  -o OPDIR, --opdir OPDIR
                        The output directory.
  -n PROCESS, --process PROCESS
                        Maximum of threads to be used.
  -v, --version         show program's version number and exit
```
HELIANO 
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
