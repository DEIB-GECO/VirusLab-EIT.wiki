## Running example

Used project: <a id="raw-url" href="https://github.com/DEIB-GECO/VirusViz/blob/main/usa_6states_nov20_jan21.json.gz?raw=true">[usa_6states_nov20_jan21]</a>


From [ViruSurf](http://geco.deib.polimi.it/virusurf/), we extracted a project of 2695 sequences with the following query:
`taxon_name: ["severe acute respiratory syndrome coronavirus 2"], country: ["usa"], region: ["california","florida","wisconsin","massachusetts","maryland","washington"], submission_date: {"min_val":"2020-11-25","max_val":"2021-01-29","is_null":false}, collection_date: {"min_val":"2020-11-01","max_val":"2021-01-15","is_null":false}`.
Please note that the ViruSurf DB is periodically updated, therefore the number of results of queries, repeated at different time points may slightly change.

We created three groups, based on the 'collection_date' attribute:
* November 2020 [2020-11-01, 2020-11-30]
* December 2020 [2020-12-01, 2020-12-31]
* January 2021 [2021-01-01, 2021-01-15]

Then, we employed the [Group comparison](Group-comparison) page to compare the three tracks representing the sequence variants of the three groups. 
The amino acid mode was selected and the Spike protein observed. 
From the dropdown menu "Highlight region", we selected the variants in the Spike that belong to the "UK strain" (as defined [here](https://virological.org/t/preliminary-genomic-characterisation-of-an-emergent-sars-cov-2-lineage-in-the-uk-defined-by-a-novel-set-of-spike-mutations/563)):
* HV 69-70 deletion
* Y144 deletion
* N501Y
* A570D
* P681H
* T716I
* S982A
* D1118H

<p align="center">
<img src="images/examples/manuscript-running-example.png" width="1000">
</p>


We note that bars consistently become higher with the progression of time. 
The Y-axis maximum value is set to the number of sequences of the most present variant in all the tracks (i.e., 211 units in the third track). Variants that are present in more than 93% of sequences are filtered to remove the confusing effect of frequent variants, such as D614G, now present in the great majority of sequences.  
We further highlight in red two variants of particular concern:
1. the Asparagine (N) mutating into Tyrosine (Y) at position 501, possibly decreasing the neutralizing activity of convalescent plasma (see [Wang et al., 2020](https://www.nature.com/articles/s41586-021-03324-6));
1. the Proline (P) mutating into Histidine (H) at position 681, directly adjacent to the S1/S2 furin cleavage site, shown to promote the viral entry into lung cells (see [Hoffman et al., 2020](https://www.sciencedirect.com/science/article/pii/S1097276520302641)).

Note that the red portions only cover part of the bars, as the rest of them represent changes into different amino acids.
In addition to the B.1.1.7 variants, we can observe additional variants whose presence is increasing: see positions 13, 152, 452. 
It may be interesting to investigate these variants further for their potential effects.




## Use case 
### South African variants in most recent US sequences

Used projects: 
* <a id="raw-url" href="https://github.com/DEIB-GECO/VirusViz/blob/main/usa_southafrican_var.json.gz?raw=true">[usa_southafrican_var]</a> (composed)
* <a id="raw-url" href="https://github.com/DEIB-GECO/VirusViz/blob/main/usa_6states_nov20_jan21.json.gz?raw=true">[usa_6states_nov20_jan21]</a> (initial project 1)
* <a id="raw-url" href="https://github.com/DEIB-GECO/VirusViz/blob/main/usa_4states_feb21_user.json.gz?raw=true">[usa_4states_feb21_user]</a> (initial project 2)


The first dataset is retrieved from ViruSurf using the same query of the [Running example](Manuscript-examples#manuscript-running-example).

Then, we simulate a scenario in which a user provides novel sequences to be analyzed within VirusViz. 
To this end, we selected from [NCBI Virus portal](https://www.ncbi.nlm.nih.gov/labs/virus/vssi/#/virus?SeqType_s=Nucleotide&VirusLineage_ss=Severe%20acute%20respiratory%20syndrome%20coronavirus%202,%20taxid:2697049)
36 sequences submitted on February 16-17 from four US States. 
We thus prepared the two following files:
* <a id="raw-url" href="https://github.com/DEIB-GECO/VirusViz/blob/main/user-36sequences.fasta?raw=true">[user-36sequences.fasta]</a>
* <a id="raw-url" href="https://github.com/DEIB-GECO/VirusViz/blob/main/user-36sequences.csv?raw=true">[user-36sequences.csv]</a>
that were processed with the [VirusViz pipeline](http://genomic.deib.polimi.it/virusviz/static/#!/fasta) for a processing time that may take from 30 minutes up to one hour depending on the current load of our servers.

When ready, the project can be saved on the local machine, e.g., with name `usa_4states_feb21_user`.

We then compare these new more recent sequences against sequences in the running example (submitted up to January 29th).
To analyse the two projects together, we merge the new project with the previously saved `usa-6states-nov20-jan21`, whose three groups are displayed in the figure of the [Running example](Manuscript-examples#manuscript-running-example); we also build a new group with all the sequences belonging to the user-input batch.

In the figure below, we comparatively inspect the 4 groups by focusing on
a portion of the N protein, where we highlight one of the 9 variants pertaining to the B.1.351 lineage (see [Tegally et al., 2020](http://dx.doi.org/10.1101/2020.12.21.20248640)), named the 501.V2 or _South African variant_ and characterized as the [B.1.351 lineage](https://cov-lineages.org/global_report_B.1.351.html). 

We observe the T205I amino acid change in the nucleocapsid protein, which has been highlighted in blue in the figure.
Even if the sample size of the last group is small, we observe that its presence is increasing over time.
The figure has been realized by zooming 1.5 x the default Y-axis options and selecting the X-axis range 180-220 of N protein.



<p align="center">
<img src="images/examples/manuscript-use-case-3.png" width="750">
</p>

