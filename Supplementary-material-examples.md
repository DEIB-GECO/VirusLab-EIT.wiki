## The birth of the UK variant

Used project: <a id="raw-url" href="https://github.com/DEIB-GECO/VirusViz/blob/main/uk_strain_escalation.json.gz?raw=true">[uk_strain_escalation]</a>

According to a [tweet by Emma Hodcroft](https://twitter.com/firefoxx66/status/1338533710178775047) posted on December 14th, 2020, a new variant was observed in the United Kingdom, showing a specific combination of co-occurring amino acid changes (namely a substitution N501Y and two deletions at positions 69 and 70 of the Spike protein).
Shortly after, the variant was better defined as a wider set of co-occurring amino acid changes in a [post on Virological](https://virological.org/t/preliminary-genomic-characterisation-of-an-emergent-sars-cov-2-lineage-in-the-uk-defined-by-a-novel-set-of-spike-mutations/563) (a virology forum widely adopted by the scientific community) and later declared a Variant of Concern with code VOC-202012/01 (see [COG-UK report](https://www.cogconsortium.uk/wp-content/uploads/2021/01/Report-2_COG-UK_SARS-CoV-2-Mutations.pdf)).

To reproduce the growth of this variant, on May 2nd, 2021 we retrieved from ViruSurf 64850 good quality sequences (we set a condition forcing the number of unknown nucleotides to be < 5%), collected in the United Kingdom from mid-October until mid-December. 

On VirusViz, we then prepared four groups, each containing sequences collected in a two-week period (second half of October, first and second half of November, first half of December), and opened the four groups on the [Group comparison](Group-comparison) page on the full Spike protein, so to observe the behavior of the N501Y amino acid change. 
As shown in the figure below, we noted a clear increase, from the 
second half of October (1% of available sequences present the mutation), 
to the first half of November (5% of available sequences present the mutation), 
throughout the second half (13%), 
and considerably growing during the first half of December (36%). 
Note that we highlighted with blue vertical lines the amino acid changes belonging to the B.1.1.7 lineage, available as a predefined region in the [Region definition](Region-definition) page.
They correspond to amino-acid changes of the UK variant, which have now become well known (as of May 2021, the UK variant is dominant in the UK and many other countries).

<p align="center">
<img src="images/uk-suppl.png" width="800">
</p>


Then, on VirusViz, we also observed the overall distribution during this two-month period in England, Wales, and Scotland reported as three different regions of the UK country. We built three groups by a metadata selection on the `region' metadata attribute; the comparison shown in the figure below indicates that the change was most present in England (44%) than in Scotland (10%) and Wales (6%).  

<p align="center">
<img src="images/uk-suppl2.png" width="800">
</p>






## The growth of the Californian variant

Used project: <a id="raw-url" href="https://github.com/DEIB-GECO/VirusViz/blob/main/californian_variant.json.gz?raw=true">[californian_variant]</a>

From a [JAMA Network research letter](https://jamanetwork.com/journals/jama/fullarticle/2776543) dated February 11, 2021, we read that a novel Californian variant is increasing its presence.
This is defined by five mutations:
* ORF1a: I4205V (corresponding to I65V in NSP9), 
* ORF1b: D1183Y (corresponding to D206Y in NSP13), 
* Spike: S13I,
* Spike: W152C,
* Spike L452R

and has been designated as CAL.20C, or 20C/S:452R (according to [NextStrain](https://nextstrain.org/) nomenclature), or B.1.429 (using [Pangolin lineages](https://cov-lineages.org/)).
To reproduce the growth of this variant, on May 2nd, 2021 we retrieved from ViruSurf 25436 sequences,
collected in California from November 2020 until February 2021. 
We then built four separate groups, one for each month in the given period, and compared their variant distributions. The region highlighted in blue, one of the predefined regions in the [Region definition](Region-definition) page, indicates amino acid changes that represent the variant for the three proteins Spike, NSP9, and NSP13. 
In the figure below we can appreciate the result from VirusViz for the Spike protein (positions 13, 152, and 452).

<p align="center">
<img src="images/cali-spike.png" width="800">
</p>

In the figure below we see the results for NSP9 (position 65).

<p align="center">
<img src="images/cali-nsp9.png" width="800">
</p>

In the figure below we see the results for NSP13 (position 206).

<p align="center">
<img src="images/cali-nsp13.png" width="800">
</p>




## New York comparisons

Used project: <a id="raw-url" href="https://github.com/DEIB-GECO/VirusViz/blob/main/ny_comparisons.json.gz?raw=true">[ny_comparisons]</a>


From the [CDC Variant Report](https://www.cdc.gov/coronavirus/2019-ncov/cases-updates/variant-surveillance/variant-info.html) updated on May 5th, 2021 we learn that a novel variant, namely B.1.526, has become "of interest", as it is increasing its presence. This has been informally called "New York variant", as it was first detected in this US state. With VirusViz we confirmed this increased presence: on May 2nd, 2021 we downloaded 3918 sequences from ViruSurf collected in New York State.
First, we used the [Group comparison](Group-comparison) functionality by grouping all the retrieved sequences according to their 'lineage' metadata attribute. 
In the figure below, we show those lineages with the highest number of occurrences in the full population of sequences; note that lineages B.1.1.7 (UK, marked with a green rectangle) and B.1.429/B.1.427 (California, marked with a blue rectangle) are present, but also note lineages B.1.526, B.1.526.1, and B.1.526.2 (red rectangle), which are collectively the most numerous.

<p align="center">
<img src="images/ny-lineage2.png" width="800">
</p>

Then, in the figure below we focus on the distributions of these three lineages, which are currently reported as Variants of Concern or of Interest in the CDC report: B.1.1.7, B.1.429, and B.1.526.

<p align="center">
<img src="images/ny.png" width="800">
</p>