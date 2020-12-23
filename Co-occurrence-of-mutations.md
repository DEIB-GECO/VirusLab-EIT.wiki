## S type and L type of SARS-CoV-2

Used datasets: 
[Asia S type ViruSurf](http://genomic.elet.polimi.it/ftp/virusviz/vs_asia_s84.json.gz),
[Asia L type ViruSurf](http://genomic.elet.polimi.it/ftp/virusviz/vs_asia_l84.json.gz),
[Asia S type ViruSurf_GISAID](http://genomic.elet.polimi.it/ftp/virusviz/vsg_asia_s84.json.gz),
[Asia L type ViruSurf_GISAID](http://genomic.elet.polimi.it/ftp/virusviz/vsg_asia_l84.json.gz),
[Merged project](http://genomic.elet.polimi.it/ftp/virusviz/asia_s84l.json.gz)

In this example we show that it is possible to use conjunctively datasets from ViruSurf (containing GenBank, RefSeq, COG-UK and NMDC) and from ViruSurf_GISAID. 

On ViruSurf we ask: 
1. We retrieve 86 sequences by querying ``taxon_name: ["severe acute respiratory syndrome coronavirus 2"], is_complete: [true], collection_date: {"min_val":null,"max_val":"2020-05-31","is_null":false}, geo_group: ["asia"]``
and adding the amino acid query ``product: ["ns8 (orf8 protein)"], sequence_aa_original: ["l"], sequence_aa_alternative: ["s"], start_aa_original: {"min_val":84,"max_val":84}``.
1. We retrieve 564 sequences by asking the "control" of the cases retrieved at point 1. (i.e., all the sequences with same metadata conditions that DO NOT present such variant) with the specific function provided within ViruSurf.

Similarly, on ViruSurf_GISAID we ask: 
1. We retrieve 1113 sequences by querying  ``geo_group: ["asia"], collection_date: {"min_val":null,"max_val":"2020-05-31","is_null":false}, is_complete: [true]`` and adding the amino acid query ``product: ["ns8 (orf8 protein)"], sequence_aa_original: ["l"], sequence_aa_alternative: ["s"], start_aa_original: {"min_val":84,"max_val":84}``. We then press "APPLY GISAID SPECIFIC" (so we exclude sequences that were already included in the ViruSurf search. We now obtain 1069 sequences.
1. We retrieve 10501 sequences by ask the "control" of the cases retrieved at point 1. (i.e., all the sequences with same metadata conditions that DO NOT present such variant) with the specific function provided within ViruSurf_GISAID.

One after the other, we open each of the four projects by merging them with each other (see how to merge [here](https://github.com/DEIB-GECO/VirusViz/wiki/Session-management#merge-two-projects)). We thus obtain a new project of 12220 sequences, which we analyze at the level of amino acids.

The L84S variant was first studied by [Tang et al., 2020](https://doi.org/10.1093/nsr/nwaa036) and then debated on a [post on Virological.org](https://virological.org/t/response-to-on-the-origin-and-continuing-evolution-of-sars-cov-2/418).
We are interested in analyzing separately the "S type" (original type) and the "L type" (alternative type), to see if there are particular behaviors for these two groups.

We create two groups, based on the sourceProject value; for example, to create the "S type" group, we select the two projects from ViruSurf and ViruSurf_GISAID which held the cases with the mutation. To create the "L type" group we select the two projects containing the "controls".

<p align="center">
<img src="images/examples/s_type.png" width="850">
</p>

In the NS8 (ORF8) protein, the same where the L84S is located (highlighted in red), we observe that "S type" sequences also have significantly more occurrences of V62L and E92K then the "L type" sequences.

<p align="center">
<img src="images/examples/s_type1.png" width="1000">
</p>




## Individuals with heteroplasmy

Used dataset: 
[Heteroplasmy](http://genomic.elet.polimi.it/ftp/virusviz/heteroplasmy.json.gz)

[Tang et al., 2020](https://doi.org/10.1093/nsr/nwaa036) also suggests that patients that have the genotype Y (C or T) at both positions 8782 and 28144 (differing from the general trend of having respectively C and T) could have been infected with viruses from multiple strains of different types. 

From ViruSurf we produce the set of sequences that meet these requirement:
* From the metadata search: `` taxon_name: ["severe acute respiratory syndrome coronavirus 2"], is_complete: [true]``
* From the Nucleotide variant search: ``sequence_original: ["c"], sequence_alternative: ["y"], start_original: {"min_val":8782,"max_val":8782}'' and ``sequence_original: ["t"], sequence_alternative: ["y"], start_original: {"min_val":28144,"max_val":28144}``

The result includes only 5 sequences. With VirusViz, we observe the distribution of nucleotide variants in these 5 sequences and observe that 
other C->Y mutations appear in:
* position 3037 (four sequences) 
* position 14408 (three sequences)

These observations  may further support the hypothesis of heteroplasmy. 

<p align="center">
<img src="images/examples/9.png" width="850">
</p>



## Mutations co-occuring with D614G?

Used datasets:
[Original type D](http://genomic.elet.polimi.it/ftp/virusviz/d614.json.gz),
[Alternative type G](http://genomic.elet.polimi.it/ftp/virusviz/g614.json.gz),
[Merged](http://genomic.elet.polimi.it/ftp/virusviz/d614g.json.gz)

```diff
- Please note! -
This example requires loading very big datasets. It may not work on machines with limited RAM capability.
```



Inspired by [Korber et al., 2020](https://doi.org/10.1016/j.cell.2020.06.043), 
we start an analysis driven by the differences of strains with the original Aspartic acid (D) in position 614 of Spike with strains with the alternative Glycine (G) amino acid in the same position. 

From ViruSurf GISAID we build two projects:
* ``taxon_name: ["severe acute respiratory syndrome coronavirus 2"], is_complete: [true] with D614G (109961 sequences)``
* ``taxon_name: ["severe acute respiratory syndrome coronavirus 2"], is_complete: [true] without D614G (16397 sequences)``

We merge them in VirusViz and prepare four groups:  with the G amino acid (before and from April onwards), with the original D amino acid (before and from April onwards).

We are interested in understanding if these groups have different behaviors in other proteins. 

For example, the D variant in the nucleocapsoid protein has a higher incidence of mutations in the position 13. 
P is mutated to a set of other possible amino acids. This mutation appeared more after April than before
Moreover, there is interesting behaviour of the pair of mutations occurring in 203 and 204 positions.
For convenience, in the figure we only show the details for 204 but percentages apply in the same exact way for 203.
The mutation is clearly more present in the G614 variant (26% before April, 42% after April) but also in the D614 variant showed an increase (from 1% before April to 5% after).

<p align="center">
<img src="images/examples/d614g.png" width="850">
</p>