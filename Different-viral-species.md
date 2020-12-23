## SARS-CoV-2 Egypt and Saudi Arabia

Used dataset: 
[SARS-CoV-2 Egypt+Saudi Arabia](http://genomic.elet.polimi.it/ftp/virusviz/sars_cov_2_egypt_sa.json.gz)

From ViruSurf we retrieved 289 sequences corresponding to the following search:
``taxon_name: ["severe acute respiratory syndrome coronavirus 2"], is_complete: [true], country: ["egypt","saudi arabia"]``

We compared the nucleotide distribution of the two distinct countries and observed significant differences, some of which are pointed out in this screenshot (see  that variants at positions 14408 and 18877 show a considerably different percentage in the two countries).

<p align="center">
<img src="images/examples/other1.png" width="1000">
</p>

We then observe the distribution of amino acid changes in the Spike protein. It is clear that, a part from the famous D614G mutation, 
and 9 occurrences of Q677H, the protein has not mutated much in this dataset.

<p align="center">
<img src="images/examples/other2.png" width="1000">
</p>



## MERS-CoV Egypt and Saudi Arabia

Used dataset: 
[MERS-CoV Egypt+Saudi Arabia](http://genomic.elet.polimi.it/ftp/virusviz/mers_egypt_sa.json.gz)

From ViruSurf we retrieved 266 sequences corresponding to the following search:
```taxon_name: ["middle east respiratory syndrome-related coronavirus"], is_complete: [true], country: ["saudi arabia"]``` 

This dataset is composed by only 3 sequences from Egypt, while all the others were collected in Saudi Arabia in a time period from 2012 to the beginning of 2019. About one third of the dataset is composed by sequences coming from the non-human hosts: camels and dromedaries.

<p align="center">
<img src="images/examples/other4.png" width="1000">
</p>

First of all, we notice that the distribution of nucleotide variants is much denser than the one of SARS-CoV-2 for the same two countries observed in the previous example.

<p align="center">
<img src="images/examples/other3.png" width="1000">
</p>

In the Population description we can inspect a list of mutations contained in the dataset. Many mutations are present in the full dataset.

 
<p align="center">
<img src="images/examples/other5.png" width="1000">
</p>

We employ heterogeneity scores as a measure of the degree of heterogeneity (based on the number of nucleotide and amino acid mutations) among the different sequences of the considered set. 
We prepare 3 groups, one for each host type present in the dataset; then 
we compare the scores obtained by the different hosts and by the full dataset.
Humans are the ones with the most heterogeneous corpus of sequences, while intrinsic heterogeneity among camels is the lowest one.

<p align="center">
<img src="images/examples/other8.png" width="1000">
</p>

Finally, we observe the distribution of variants on the Spike protein, that we put in comparison with the distribution observed in the previous example, representing the SARS-CoV-2 population extracted from Egypt and Saudi Arabia individuals.
It seems that, currently, SARS-CoV-2 presents much less mutations.


<p align="center">
<img src="images/examples/compare.png" width="1000">
</p>

## Dengue Virus 1 in Brazil

Used dataset:
[Dengue 1 Brazil](http://genomic.elet.polimi.it/ftp/virusviz/dengue_brazil.json.gz)


We retrieved 39 sequences from ViruSurf with the following query: 
``taxon_name: ["dengue virus 1"], country: ["brazil"], is_complete: [true]`` 
and observed the distribution of mutations in the RdRp protein, which has about 9 mutations that are present in all sequences, while about five that are present in half of the dataset.

<p align="center">
<img src="images/examples/other7.png" width="1000">
</p>

