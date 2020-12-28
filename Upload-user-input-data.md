Once inside the “Upload your sequences” option, 
the user has two choices:

1. Upload and process user-uploaded raw data (FASTQ) with corresponding metadata
1. Upload and process user-uploaded consensus sequence data (FASTA) with corresponding metadata 

<p align="center">
<img src="images/viruslab-loading.png" width="550">
</p>


### Import your FASTQ files

The Raw Data Analysis pipeline is not standard, as it must be performed according to the sequencing technology available at the sequencing station (i.e Illumina, Nanopore, PacBio); in many cases this step is not required as the user can provide FASTA sequences directly as input. For pilot cases, we develop a prototype pipeline applicable to Illumina raw data, the most widespread technology currently for the sequencing of genomic data.  

From the VirusLab interface, the user can provide a zip file containing raw data (agreed with [our contact](anna.sandionigi@quantiaconsulting.com)), together with a CSV with metadata file, and submit the data for the analysis, by clicking on IMPORT.
We strongly suggest to provide also an email to be notified once the process finishes. 
This process may require long time according to the size and complexity of the submitted sample.


### Import your FASTA sequences

The user may select two files, following the formatting guidelines provided in the interface: 
* one multi-FASTA file: where headers are of the form >[sequence_id] (e.g., >MW255832.1) and sequences are appended one after the other.
* one CSV file containing metadata:
    * a comma-separated-values file (tsv is not supported) where the first column is named "id" and contains the same various [sequence_id] provided in the FASTA file;
    * date fields should be provided in the form yyyy-mm-dd;
    * string fields do not support comma as a separator (alternatives can be used, e.g., "+", "-", "|", ";" etc.)
 
<p align="center">
<img src="images/viruslab-loading-fasta.png" width="550">
</p>

The user may choose to process sequences belonging to different kinds of viruses. For now we support a list of 13 viruses, each identified by its [taxonomy id on NCBI](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi).

<p align="center">
<img src="images/taxonomy.png" width="350">
</p>
 
As processing may take a long time, a waiting screen is shown; here the user may provide her email address to be notified when the process is completed, or simply save the URL in her bookmarks/notes for later check.

<p align="center">
<img src="images/loading-fasta.png" width="550">
</p>
 

Once this process has completed, the user lands on VirusLab home page, which includes a choice panel for managing four distinct exploration screens [VirusLab home page](VirusLab-home-page) to analyze the uploaded dataset. The project can be reached both by clicking on the link provided in the mail sent by the system, or opening on a browser tab the URL saved when sending the FASTA+CSV files to be processed.
