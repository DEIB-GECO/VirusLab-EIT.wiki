## European population before and after summer vacations

Used datasets: [European vacation](http://genomic.elet.polimi.it/ftp/virusviz/european_vacation_no_italy.json.gz), 
[New Italian cases](http://genomic.elet.polimi.it/ftp/virusviz/european_vacation_italy.json.gz), 
[merged into European vacation with Italy](http://genomic.elet.polimi.it/ftp/virusviz/european_vacation_with_italy.json.gz)

From ViruSurf GISAID we extracted 7533 sequences by selecting:
``host_taxon_name: ["homo sapiens"], geo_group: ["europe"], 
country: ["spain","france","netherlands","switzerland","belgium","ireland","norway","latvia","sweden","germany"], 
collection_date: {"min_val":"2020-06-01","max_val":null,"is_null":false}``

VirusViz interface allows to compose four groups from the initial population:
* European cases (except Spain) from June to August
* European cases (except Spain) from September
* Spanish cases from June to August
* Spanish cases from September

<p align="center">
<img src="images/examples/european_vacations_groups.png" width="850">
</p>



<p align="center">
<img src="images/examples/european_vacations_1.png" width="1000">
</p>


We compare these cases in VirusViz, focusing on the Spike protein view.
In particular, we highlighted in red three variants:
* A222V: a preprint by [Hodcroft, et al., 2020](https://doi.org/10.1101/2020.10.25.20219063), identifies this mutation as the representative one of the 20A.EU1 cluster, which spread around Europe after tourists came back from Spain to their home countries. 
* S477N (from [Hodcroft, et al.](https://doi.org/10.1101/2020.10.25.20219063)) identifying the 20A.EU2 cluster).
* The very famous D614G (see [Korber et al., 2020](https://doi.org/10.1016/j.cell.2020.06.043)).

In our interface we can confirm that A222V was previously prevalent in Spain, while from September it also reached other European countries. 
We observed that, in the opposite direction, the D614G was less present in Spain (and more outside of Spain) before summer, and its occurrence increased possibly after tourists brought it to Spain. Instead, for the other important mutation S477N we do not observe particular behaviors in this case study.

Later, we merge the analyzed dataset with 170 new sequences from Italy:
``country: ["italy"], collection_date: {"min_val":"2020-06-01","max_val":null,"is_null":false}, host_taxon_name: ["homo sapiens"]`` 

The behavior of A222V is confirmed also here: see that Italian samples before September 2020 did not show this mutation while several appear after.

<p align="center">
<img src="images/examples/european_vacations_2.png" width="850">
</p>








## Italian cases with patient conditions 

Used dataset: [Recent Italian cases](http://genomic.elet.polimi.it/ftp/virusviz/recent_italian_cases.json.gz)

Here we provide a more detailed analysis on Italian cases: 
we prepared a dataset of 160 recent cases uploaded from Italian sequencing centers. 
Italy has had a boost of submissions in October and November, especially from the southern regions.
We submitted the dataset to the dedicated endpoint [http://genomic.deib.polimi.it/virusviz/static/#!/fasta](http://genomic.deib.polimi.it/virusviz/static/#!/fasta) (see how to upload user data [here](https://github.com/DEIB-GECO/VirusViz/wiki/Upload-user-input-data)).

<p align="center">
<img src="images/examples/italian_population.png" width="850">
</p>

In this dataset we also have metadata on Patients symptomps, we want to understand if there is evidence of particular incidence or absence of the mutations R203K and G204R in patients that are, specifically, asymptomatic, paucisymptomatyc, or symptomatic. Percentages are 56%, 27% and 40% respectively.

<p align="center">
<img src="images/examples/3d1.png" width="850">
</p>
<p align="center">
<img src="images/examples/3d2.png" width="850">
</p>







## Mutation in USA leading to higher binding affinity to human ACE2

Used dataset: [SARS-CoV2 USA after June](http://genomic.elet.polimi.it/ftp/virusviz/usa_v367f.json.gz)

From ViruSurf GISAID we extract 12809 sequences by selecting 
``country: ["usa"], is_complete: [true], collection_date: {"min_val":"2020-06-01","max_val":null,"is_null":false}``

[Ou et al., 2020](https://doi.org/10.1101/2020.03.15.991844) analyses important variants located in the Receptor Binding Domain (i.e.,  a key part of the Spike protein that allows it to gain entry into host cells). In particular, they claim that "the mutant type with V367F mutation  displayed higher binding affinity to human ACE2, likely due to the enhanced structural stabilization of the RBD beta-sheet scaffold."
In our dataset the V367F is observed in 11 sequences.

<p align="center">
<img src="images/examples/2.png" width="850">
</p>

To understand the composition of these 11 sequences, we can create a group characterized by the observed mutation. See the dedicated page on [Groups](https://github.com/DEIB-GECO/VirusViz/wiki/Groups), to learn how to build sub-populations of your dataset using an amino acid variant filter. In the Population screen, we select the group named "V367F" and can inspect several information about metadata composition.

<p align="center">
<img src="images/examples/2b.png" width="850">
</p>

In addition, we also see a list of amino acid variants observed in the groups, along with a list of variants with associated effects (reported from recent literature works (see our Knowledge Base explained [here](https://github.com/DEIB-GECO/VirusViz/wiki/Knowledge-base)). It is noteworthy that the observed mutation V367F is co-present in sequences with other important variants showing "lower_protein_stability" such as the Spike D614G (in all 11 sequences), the ORF3a Q57H (in 6 sequences) or the NSP2 T85I (in 5 sequences).


<p align="center">
<img src="images/examples/2c.png" width="850">
</p>






## Higher viral transmission/infectivity mutations

Used dataset: [SARS-CoV2 USA five States](http://genomic.elet.polimi.it/ftp/virusviz/usa_1200.json.gz)

We get from ViruSurf the following 1206 sequences by searching: 
``taxon_name: ["severe acute respiratory syndrome coronavirus 2"], country: ["usa"], region: ["wisconsin","florida","virginia","minnesota","south carolina"], is_complete: [true], collection_date: {"min_val":"2020-06-01","max_val":null,"is_null":false} ``

We then build two groups (see [Groups page](https://github.com/DEIB-GECO/VirusViz/wiki/Groups)) called: 
* _higher_viral_transmission_ (characterized by the variant Q57H in ORF3a, which in the [Knowledge base](Knowledge-base) is identified as leading to higher viral transmission)
* _higher_infectivity_ (characterized by the KB variant D614G in Spike and P323L in NSP12, which in the [Knowledge base](Knowledge-base) are identified as leading to higher infectivity)

We observe them through the Compare screen.  By zooming into the NSP2 sub-protein span along the nucleotide chain, we notice small difference in position 1059. In the first group the mutation C->T has a lower incidence (44%) with respect to the second group (78%).

<p align="center">
<img src="images/examples/4.png" width="850">
</p>

Then,  we go to check how this change applies at the amino acid level.


<p align="center">
<img src="images/examples/4b.png" width="850">
</p>


At this level the nucleotide change translates into a T->I change (Threonine to Isoleucine), due to the C->T change occurred in the central nucleotide of a codon. In the knowledge base we observe that this change is
annotated as leading to a lower protein stability effect (linked publication by [Laha et al, 2020](https://doi.org/10.1016/j.meegid.2020.104445)). According to this analysis it seems that this mutation appears more frequently in sequences characterized by Q57H than in the ones with D514G-P323L (which are wide-spread mutations, present in almost all recently collected sequences).