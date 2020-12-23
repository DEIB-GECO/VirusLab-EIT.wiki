Once inside the “Upload your sequences” option, the user may select two files, following the formatting guidelines provided in the interface: 
* one multi-FASTA file: where headers are of the form >[sequence_id] (e.g., >MW255832.1) and sequences are appended one after the other.
* one CSV file containing metadata:
    * a comma-separated-values file (tsv is not supported) where the first column is named "id" and contains the same various [sequence_id] provided in the FASTA file;
    * date fields should be provided in the form yyyy-mm-dd;
    * string fields do not support comma as a separator (alternatives can be used, e.g., "+", "-", "|", ";" etc.)
 
<p align="center">
<img src="images/user-upload.png" width="550">
</p>

As processing may take a long time, a waiting screen is shown; here the user may provide her email address to be notified when the process is completed, or simply save the URL in her bookmarks/notes for later check.

<p align="center">
<img src="images/loading-fasta.png" width="550">
</p>
 

Once this process has completed, the user lands on VirusViz home page, which includes a choice panel for managing four distinct exploration screens [VirusViz home page](VirusViz-home-page) to analyze the uploaded dataset. The project can be reached both by clicking on the link provided in the mail sent by the system, or opening on a browser tab the URL saved when sending the FASTA+CSV files to be processed.
