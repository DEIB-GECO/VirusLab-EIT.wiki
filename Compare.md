This screen allows to compare the variants distributions of multiple sub-populations (by providing their tracks one after the other. 
As the “Distribution” screen, it provides two working modes: nucleotides or amino acids mutations.

Two comparison options are available:
*	Comparing tracks based on the distinct values of a specific metadata, chosen by the user
*	 Comparing tracks representing groups defined by the user in the “Groups” screen

As in the previous screen, also here the user is given the possibility to highlight a specific sequence or specific variants (also from KB). 
In the figure below we show an example use of this screen, employing the amino acid working mode, comparing tracks based on the ‘Country’ metadata, therefore listing European countries such as United Kingdom, Italy, Malta, etc. 
We have selected the Spike protein and highlighted the mutation A222V which appeared in Spain during the Summer 2020.
 
Here we show the 'Compare' screen of VirusLab, a comparative representation of the variants’ distributions in different groups of the observed population


 <p align="center">
<img src="images/compare-new.png" width="850">
</p>


Note that we have added two advanced features:
* To only show variants that appear in up to a certain user-defined percentage of the sample
* To change the range represented in the Y-axis of the tracks. The default maximum value represented on the Y-axis is the **number of sequences represented in that group** (equal to the number in parenthesis indicated after the name of the track);  the user can instead select to set the **most present variant** count as such maximum value on the track. 

In the figure below, for example, we are only showing bars of variants present in less than 84% of the sample.
In addition, we chose the "most present variant" as the maximum value on the Y-axis. 
As a result, in the Serbia track, with a total of 3 sequences, we only show one variant that is present in one sequence (33%), while we hide other variants (e.g., the famous D614G) that are presente in all sequences (percentage 100%).

 <p align="center">
<img src="images/new-feature.png" width="850">
</p>