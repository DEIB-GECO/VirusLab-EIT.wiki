### Upload an existing project

<p align="center">
<img src="images/open1.png" width="600">
</p>


### Save project

<p align="center">
<img src="images/save1.png" width="600">
</p>

### Close project (return to VirusViz home)

<p align="center">
<img src="images/close1.png" width="600">
</p>



### Merge two projects

Once a project is open, it can be merged with an existing one.
We press Merge on the top right corner of the page. 

<p align="center">
<img src="images/merge1.png" width="600">
</p>

Then select a project (with json or json.gz extension) from the local file system.

<p align="center">
<img src="images/merge2.png" width="600">
</p>

The two projects merged are shown in this tab, where we can chose the name of the merged dataset. 

<p align="center">
<img src="images/merge3.png" width="600">
</p>

When we press "Merge Projects" the VirusViz home will automatically show the new merged dataset, whose number of sequences will be the sum of the two initial datasets. Groups in the two initial datasets are preserved and assigned to their initial group (and marked with a prefix specifying this). 

While in the Group or the Compare screen, the user may use the **sourceProject** metadata attribute, which is added to distinguish between sequences from the two initial groups.