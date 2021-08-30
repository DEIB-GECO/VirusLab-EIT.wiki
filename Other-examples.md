


## Higher viral transmission/infectivity mutations

Used project: 
<a id="raw-url" href="https://github.com/DEIB-GECO/VirusViz/blob/main/usa_1200.json.gz?raw=true">[SARS-CoV2 USA five States]</a>


We get from ViruSurf the following 1206 sequences by searching: 
``taxon_name: ["severe acute respiratory syndrome coronavirus 2"], country: ["usa"], region: ["wisconsin","florida","virginia","minnesota","south carolina"], is_complete: [true], collection_date: {"min_val":"2020-06-01","max_val":null,"is_null":false} ``

We then build two groups (see [Group definition](Group-definition) page) called: 
* _higher_viral_transmission_ (characterized by the variant Q57H in ORF3a, which in the [Knowledge base](Knowledge-base) is identified as leading to higher viral transmission)
* _higher_infectivity_ (characterized by the KB variant D614G in Spike and P323L in NSP12, which in the [Knowledge base](Knowledge-base) are identified as leading to higher infectivity)

We observe them through the [Group comparison](Group-comparison) page.  By zooming into the NSP2 sub-protein span along the nucleotide chain, we notice a small difference in position 1059. In the first group, the mutation C->T has a lower incidence (44%) with respect to the second group (78%).

<p align="center">
<img src="images/examples/4.png" width="850">
</p>

Then,  we go to check how this change applies at the amino acid level.


<p align="center">
<img src="images/examples/4b.png" width="850">
</p>


At this level, the nucleotide change translates into a T->I change (Threonine to Isoleucine), due to the C->T change occurred in the central nucleotide of a codon. In the knowledge base, we observe that this change is
annotated as leading to a lower protein stability effect (linked publication by [Laha et al, 2020](https://doi.org/10.1016/j.meegid.2020.104445)). According to this analysis, it seems that this mutation appears more frequently in sequences characterized by Q57H than in the ones with D514G-P323L (which are widespread mutations, present in almost all recently collected sequences).





## Individuals with heteroplasmy

Used project: 
<a id="raw-url" href="https://github.com/DEIB-GECO/VirusViz/blob/main/heteroplasmy.json.gz?raw=true">[Heteroplasmy]</a>


[Tang et al., 2020](https://doi.org/10.1093/nsr/nwaa036) also suggests that patients that have the genotype Y (C or T) at both positions 8782 and 28144 (differing from the general trend of having respectively C and T) could have been infected with viruses from multiple strains of different types. 

From ViruSurf we produce the set of sequences that meet these requirements:
* From the metadata search: `` taxon_name: ["severe acute respiratory syndrome coronavirus 2"], is_complete: [true]``
* From the Nucleotide variant search: ``sequence_original: ["c"], sequence_alternative: ["y"], start_original: {"min_val":8782,"max_val":8782}'' and ``sequence_original: ["t"], sequence_alternative: ["y"], start_original: {"min_val":28144,"max_val":28144}``

The result includes only 5 sequences. With VirusLab, we observe the distribution of nucleotide variants in these 5 sequences and observe that 
other C->Y mutations appear in:
* position 3037 (four sequences) 
* position 14408 (three sequences)

These observations may further support the hypothesis of heteroplasmy. 

<p align="center">
<img src="images/examples/9.png" width="850">
</p>



