[ViruSurf](http://geco.deib.polimi.it/virusurf/) is an integrated database search server for virus sequences and their variants (on the nucleotide and amino acid level). 

A complete documentation (that holds for both systems) is provided [HERE](https://github.com/DEIB-GECO/vue-metadata/wiki).

The web interface enables expressing complex search queries in a simple way; arbitrary search queries can freely combine conditions on attributes from drop-down menus expressing metadata attributes and their values.

For example here we are filling the field of Country with multiple values (accepted as a disjunctive conditions).

<p align="center">
<img src="images/virusurf_gisaid_input.png" width="650">
</p>

Here we are filling the collection date field, using a calendar mask, to select starting and ending dates of a time period to be considered.

<p align="center">
<img src="images/virusurf_gisaid_date.png" width="650">
</p>

The user may also choose particular filters on amino acid variants or nucleotide variants.

<p align="center">
<img src="images/virusurf2.png" width="650">
</p>

The results table is computed automatically after each change in the filters.

At the bottom of the page the user will she the table of results, containing the information on the selected results (and the number of matched cases in the bottom bar).

**To open VirusLab, sending all the sequences selected in ViruSurf, the user should click on the VirusLab button on the top right corner of the results table.**


<p align="center">
<img src="images/virusurf4.png" width="650">
</p>


```diff
- Suggested limit of sequences -
The number of sequences that can be transferred from ViruSurf to VirusLab depends on performances of your machine. 
However we suggest to limit the size of imported datasets: 
**ViruSurf (with sequences and nucleotide/amino acid variants)**: 
user uploaded sequences at one time = 1500 (on Firefox/Safari), 300 (on Chrome/Edge)
**ViruSurf (only with amino acid variants)**: 
user uploaded sequences at one time = 50,000 (on Firefox/Safari), 20,000 (on Chrome/Edge)
```


