## Italian returning from summer vacations

Used dataset: [Recent Italian cases](http://genomic.elet.polimi.it/ftp/virusviz/italian_press.json.gz)

During the first days of November we got the news that a new mutation had arrived in all Europe starting from Spain, probably spread by 
tourist going back to their home countries. 
This came out on newspapers of all European newspapers (e.g., [Corriere della Sera](https://www.corriere.it/salute/malattie_infettive/20_novembre_02/coronavirus-seconda-ondata-europea-partita-spagna-estate-05a70872-1d1a-11eb-96cf-67d3c6522771.shtml), [UV](https://www.uv.es/uvweb/uv-news/en/news/a-new-sars-cov-2-mutation-emerged-spain-summer-spread-europe-according-a-study-1285973304159/Novetat.html?id=1286151690236&plantilla=UV_Noticies/Page/TPGDetaillNews), [The Sun](https://www.thesun.co.uk/news/13492074/new-covid-strain-spreading-faster-than-dominant-one-spain/)), 
and described in a preprint paper by [Hodcroft et al, 2020.](https://doi.org/10.1101/2020.10.25.20219063).

We were interested in confirming this happening in our own country, Italy. Thus we prepared a dataset of 160 recent cases uploaded from Italian sequencing centers (this can be done by any user by submitting FASTA + csv files to the dedicated endpoint http://genomic.deib.polimi.it/virusviz/static/#!/fasta, see how to upload user data [here](https://github.com/DEIB-GECO/VirusViz/wiki/Upload-user-input-data)).

We created groups according to:
* a time-based partition: before summer (February through May), mid summer (June through August), and after summer (September through November)
* a space-based partition: southern, central, and northern Italy 

First, we observed the difference in amount of nucleotide mutations after summer.

<p align="center">
<img src="images/examples/3.png" width="1000">
</p>

Then, as [Hodcroft et al, 2020.](https://doi.org/10.1101/2020.10.25.20219063)
reports of a SARS-CoV-2  variant called 20A.EU1, we look for the mutation that characterizes such variant: the Spike A222V mutation.

In the considered dataset we first observe a comparative variants distribution on Spike
based on the time period: as shown in the figure A222V is only present in sequences collected after summer (39%),
while sequences collected during summer had no occurrence of mutations in the 222 position,
and sequenced collected before summer only had 1 occurrence but with a different substitution (A to S, instead of A to V).

<p align="center">
<img src="images/examples/3b.png" width="1000">
</p>

We observed the distributions of Spike mutations also comparing three tracks representing different areas of Italy.
The A222V mutation is more present in sequences collected in the south of Italy than in central or northern Italy.

<p align="center">
<img src="images/examples/3c.png" width="1000">
</p>






## Has the _neovison vison_ given particular mutations to humans?

Used datasets: 
[Humans Denmark](http://genomic.elet.polimi.it/ftp/virusviz/human_denmark.json.gz),
[Minks Denmark](http://genomic.elet.polimi.it/ftp/virusviz/neo_vison_denmark.json.gz),
[Humans+Minks Denmark](http://genomic.elet.polimi.it/ftp/virusviz/human_neo_vison_denmark.json.gz)

The public debate on possible spillovers of SARS-CoV-2 virus infection from humans to other animals and back has heated in the last months. 
Two cases are worth mentioning: 
the infection in the Netherlands of the minks species "Mustela Lutreola" in June (see [news](https://www.sciencemag.org/news/2020/06/coronavirus-rips-through-dutch-mink-farms-triggering-culls-prevent-human-infections))
and the infection in Denmark of the minks species "Neovison vison" in November (see [news](https://www.aa.com.tr/en/europe/mutated-variety-of-coronavirus-found-in-danish-mink/2032390)).

We focused on the second case and retrieved data from ViruSurf_GISAID for humans in Denmark from October onwards; we got 6239 sequences: 
``country: ["denmark"], collection_date: {"min_val":"2020-10-01","max_val":null,"is_null":false}, host_taxon_name: ["homo sapiens"]``
Then, we manually uploaded 173 sequences of "Neovison vison" also coming from Denmark in the time span 1-23 November.
Finally we merged the two projects (learn how to merge [here](https://github.com/DEIB-GECO/VirusViz/wiki/Session-management#merge-two-projects)) obtaining a final project of 6412 sequences.

In this project we created 4 groups:

<p align="center">
<img src="images/examples/mink-groups.png" width="850">
</p>

First, we used the Compare screen only on the "human" group, by comparing tracks for each available collection_date value (spanning from October 5, to November 23, 2020). We checked each of the available proteins, in search for interesting mutations that stood out in the most recent tracks and did not appear in the first ones (_was there some difference between sequences collected from humans in before vs after the infection of minks?_). 
We found interesting results in protein NSP3 (specifically L1244F and N1263- mutations, see figure below, zoom in your browser to appreciate the detail!).

<p align="center">
<img src="images/examples/mink-1.png" width="1200">
</p>

Other potentially interesting mutations were D3G in M (membrane), Q62R in NS7a (ORF7a), D161Y in NSP12 (RdRp), S1588L in NSP3, and V32I in NSP4, and mutation T18I in protein NSP9, which started occurring in the second half of November in a few human cases.

Interestingly, for the two mutations L1244F and N1263- in NSP3 protein we found that they were **present in almost all the samples collected from minks**.
Instead in humans, from October to November 2020, the occurrences increased significantly (from 4% to 8% for N1263- and from 2% to 7% for L1244F).

<p align="center">
<img src="images/examples/mink-2.png" width="1200">
</p>




## Recent strain identified in England (UK)

Used datasets: 
[New UK strain](http://genomic.elet.polimi.it/ftp/virusviz/uk_strain.json.gz)


According to recent press release in major mass media [BBC](https://www.bbc.com/news/health-55308211), [NBC News](https://www.nbcnews.com/health/health-news/new-genetic-variant-coronavirus-found-u-k-n1251149), a new strain has been observed in the UK. 
Emma Hodcroft and Richard Neher have already started an analysis, reported on [Twitter](https://twitter.com/firefoxx66/status/1338533710178775047) on December 14th, 2020.

Specifically, it presents the following mutations:
* substitution N501Y
* deletion H69-
* deletion V70-

On Virusurf_GISAID we retrieved 35181 sequences by performing the following search session: 
``country: ["united kingdom"], collection_date: {"min_val":"2020-10-15","max_val":"2020-12-15","is_null":false}, region: ["england"]`` 

On VirusViz we prepared four groups, each containing sequences in two weeks (starting from mid October, through mid December)

<p align="center">
<img src="images/examples/uk-strain-2.png" width="1000">
</p>

We then used the Compare screen of VirusViz to observe 
First, we observed the behavior of the N501Y mutation in the Spike protein. There is an increasing tread from the 
second half of October (less than 1% of available sequences present the mutation), 
to the first half of November (4% of available sequences present the mutation), 
throughout the second half (13%), 
and continuing during the first half of December (17%), 
even for this period the available sequences are still few to make meaningful comparisons.

<p align="center">
<img src="images/examples/uk-strain-3.png" width="1000">
</p>

The same trend is observed for the coupled deletions at amino acid positions 69 and 70.
Interestingly, we notice that there is also another deletion at 145 position, which seems to be occurring more and more frequently with time.

<p align="center">
<img src="images/examples/uk-strain-OK.png" width="1000">
</p>

By selecting a comparison based on the metadata values of the field "lineage" we can inspect a long list of tracks, each representing the mutation distribution of one single lineage. We hear report only the interesting ones: B.1.1.49 and B.1.17 are the lineages that concentrate almost all the occurrences of the three mutations under analysis in this example

<p align="center">
<img src="images/examples/7d.png" width="850">
</p>

As of December 29th, 2020, new findings were reported on a [Virological post](https://virological.org/t/preliminary-genomic-characterisation-of-an-emergent-sars-cov-2-lineage-in-the-uk-defined-by-a-novel-set-of-spike-mutations/563) by Rambaut et al.
They illustrate the spreading of mutations of a supposedly new (virulent) cluster in the UK. While H69-, V70-, and N501Y were already anticipated in the previous days, they extended to several other mutations. We illustrate the distribution of eight mutations on the Spike protein comparing four time spans. The future spread of these critical mutations will be observable in sequences from new user-input or from [ViruSurf](http://geco.deib.polimi.it/virusurf/) or [ViruSurf_GISAID](http://geco.deib.polimi.it/virusurf_gisaid/).


<p align="center">
<img src="images/examples/PDF_UK2.png" width="1000">
</p>


This kind of analysis could be repeated by accessing data directly from COG-UK and processing the FASTA in [our dedicated endpoint](http://genomic.deib.polimi.it/virusviz/static/#!/fasta) (read more at [Upload user input data](Upload-user-input-data) section).