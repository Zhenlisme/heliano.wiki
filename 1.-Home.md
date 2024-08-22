Welcome to the heliano (v1.2.0) wiki!
# Introduction to Helitron
Helitron-like elements (HLEs) are DNA transposons. They have been found in diverse species and seem to play significant roles in the evolution of host genomes. Decades of studies show that HLEs have two main variants: HLE1 and HLE2. The HLE1 usually starts with 'TC' dinucleotide and terminates with a hairpin structure (with 'CTRR' suffix). Different from the HLE1, the HLE2 usually has a short terminal inverted repeat and a hairpin structure at 5' end.

Although known for over twenty years, HLE sequences are still challenging to identify. Our recent work shows that current tools suffers from high false positive rates and low sensitivity. For example, the HLE2 variant has been ignored by all other HLE annotators, although we found it is as prevalent in eukaryotes as the HLE1. Here, we propose HELIANO (Helitron-like elements annotator) as an efficient solution for annotating all HLE variants in genomes.

**Different variants of HLEs:** \
\
<img src="https://github.com/Zhenlisme/heliano/assets/54898847/32b1ba39-3d4c-428f-8dda-fdde63c50003" width="660" height="420">

# Workflow of HELIANO
HELIANO is an accurate HLE annotation tool which can detect and classify all known HLE variants. HELIANO is designed to first search for the HLE transposases in a given genome, then search for possible LTS-RTS pairs at both ends of transposases. HELIANO will then apply fisher's exact test to filter out fake LTS-RTS pairs. 

![GA](https://github.com/user-attachments/assets/f38b1b1f-65ba-4c97-9c60-b9a4c5e7e60d)
