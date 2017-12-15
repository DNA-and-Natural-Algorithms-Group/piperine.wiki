# Designing DNA sequences with Piperine

## Introduction

Piperine designs DNA sequences from text files that define an abstract chemical reaction network.
We have shown that this program can be used to automate the design of DNA molecules that, when properly prepared into complexes and mixed in a test-tube, will emulate the behavior of a dynamical CRN.

In order to compile a CRN definition into DNA sequences, Piperine needs to know how abstract chemical reactions are recreated using DNA molecules.
We call a "translation scheme" any algorithm that takes in an abstract chemical reaction or a list of such reactions and returns a domain-level description of DNA molecules that can emulate the theoretical system.
Piperine is packaged with two such translation schemes described in references [1] and [2].

A domain-level representation of DNA specifies the length of each DNA molecule and a set of domain complementarity rules.
This representation may also specify the nucleotide identities or ambiguity codes at specific locations.
Piperine then calls methods in the [peppercompiler](https://github.com/DNA-and-Natural-Algorithms-Group/peppercompiler) package to perform sequence symmetry minimization on the domain-level representation.
Sequence symmetry minimization ensures adherence to complementarity constraints while minimizing the prevalence of undesirable sequence motifs, spurious complementarity between domains, and sequence features within DNA molecules that may support incorrect secondary structure.

After generating a set of sequences defining a set of molecules and complexes, Piperine then calculates a set heuristic quality scores.
When multiple sets are generated, Piperine performs a variety of score and score-rank comparisons.
These list of comparisons includes: rank sum, worst rank, fractional excess, percent badness, and more.
Fractional excess and percent badness both transform a column of raw heuristic scores into values that are in proportion to the best score in that column.
The fractional excess of a sequence set under a given heuristic function is the difference between its score and the best score normalized to the best score.
Percent badness is calculated by a linear transformation of the raw scores such that the transformed values fall between 0 and 100, corresponding to the best and worst scores observed.

We do not have a model that relates heuristic scores to specific changes in strand displacement behavior, nor one to assign relative weight the heuristics, so we instead consider a large variety of comparisons and trust that the optimal sequence set will be overrepresented in the comparisons.
Therefore, we perform additional "metarank" analyses, additional rank order measures of the order statistics of the heuristic functions.
The default behavior of Piperine is to select the candidate set with the lowest sum-of-metaranks as the best of the batch provided to the selector routine.

## Example workflow: Designing sequences for the rock-paper-scissors oscillator.

To start the design process, write a text file describing the CRN of interest, an oscillator.
The rock-paper-scissors oscillator is a CRN of three species and three reactions.
Make a file named `rps.crn` with the following contents:

```
B + A -> 2B
C + B -> 2C
A + C -> 2A
```

Use the `piperine-design` command-line utility to design sequences :

```
piperine-design rps.crn
```

Once Piperine is finished generating and scoring the design candidates, it will print the winning sequence index to the screen.
At the end of this execution, 10 new files should exist: four \*.seqs files, four \*_strands.txt, the heuristics table, and the score report.

The \*_strands.txt files contain sequence definitions of the strands designed by Piperine.
For more information on interpreting the names given to sequences and complexes, look to reference [1].

## Example workflow: Adjusting toehold parameters.

To start the design process, write a text file describing the CRN of interest, in this case a chaotic attractor.
Make a file named `RW.crn` with the following contents:

```
a -> 2a
2a -> a
b + a -> 2b
b ->
a+c->
c->2c
c+c->c
```

Use the `piperine-design` command-line utility to design sequences :

```
piperine-design RW.crn
```

Piperine will not be able to produce sequences for this large of a reaction under the Srinivas2017 scheme and default toehold parameters.
The error message will look similar to this:

```
RuntimeError: Cannot make toeholds to user specification! Try target energy:7.5, maxspurious:0.65, deviation:0.47, which makes 17 toeholds.
```

In the help message for this commandline utility (`piperine-design -h`) we can find the relevant options and adjust the toehold parameters accordingly.

```
piperine-design RW.crn -m 0.7 -d 0.5
```

Relieving the toehold energetics constraints allows Piperine to produce sequences for this CRN.


## References
1. Chen, Y. J. et al. Programmable chemical controllers made from DNA. Nat. Nanotechnol. 8, 755–762 (2013).
1. Srinivas, N., Parkin, J., Seelig, G., Winfree, E. & Soloveichik, D. Enzyme-free nucleic acid dynamical systems. Science (80-. ). 358, (2017).
