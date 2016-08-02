#### Steps

The steps below, outlines the procedure followed to process, store and visualize a community-generated dataset (BAM format) via the Araport JBrowse genome browser instance. In this example, we are going to work with a TopHat-aligned BAM file representing *Arabidopsis thaliana* 3-week old seedling RNA-seq reads (from a drought control experiment) aligned to the TAIR10 Col-0 reference genome. ([*Loraine, A. E. et al., 2013*](http://www.ncbi.nlm.nih.gov/pubmed/23590974)).

Original Data File: <http://bioviz.org/pollen/A_thaliana_Jun_2009/ngs/drought_control_2.mm>  
About the data: <http://bioviz.org/pollen/A_thaliana_Jun_2009/ngs/>

+ **Step 1**: Pre-process the BAM file.
    + Make sure that the features in the BAM file are sorted by chromosome start coordinates.
    + Make sure that the reference sequence identifiers are of the form: `Chr[1-5CM]`

	In this situation, examining the `drought_control_2.mm.bam` file shows that the reference sequence IDs are of the form `chr[1-5CM]` (lower-case), which will need to be fixed.

	```
$ wget http://bioviz.org/pollen/A_thaliana_Jun_2009/ngs/drought_control_2.mm.bam
#### For BAM files, we will use samtools view/sort to organize the features
$ samtools view -h drought_control_2.mm.bam \
    | sed -e "s/SN:chr/SN:Chr/g" -e "s/\tchr/\tChr/g" \
    | samtools sort -T /tmp/drought_control_2.mm.sort -O BAM - \
    > drought_control_2.mm.sorted.bam
	```

+ **Step 2**: Index the BAM.
    + If the above step completed successfully, samtools index should have no issues building an index of the BAM file contents.

	```
#### index the BAM using samtools index
$ ls *.bam
drought_control_2.mm.bam drought_control_2.mm.sorted.bam
$ samtools index drought_control_2.mm.sorted.bam
	```

+ **Step 3**: Connect to the CyVerse Data Store via iCommands, [instructions available here](Connect-to-CyVerse-Data-Store-via-iCommands).

+ **Step 4**: Push the `samtools`-indexed BAM into the CyVerse Data Store and change permissions to enable `anonymous` access.

	```
#### transfer local file onto the remote CyVerse data store directory
$ ls *.sorted.bam*
drought_control_2.mm.sorted.bam   drought_control_2.mm.sorted.bam.bai
$ imkdir share
$ icd share
$ iput -V drought_control_2.mm.sorted.bam
$ iput -V drought_control_2.mm.sorted.bam.bai
$ ils
/iplant/home/vivek/share:
	drought_control_2.mm.sorted.bam
	drought_control_2.mm.sorted.bam.bai
#### change permissions on folder(s)/file(s) to allow `anonymous` access
$ ichmod -rV read anonymous /iplant/home/vivek/share
	```
+ **Step 5**: Prepare anonymous access URLs for files uploaded to CyVerse Data Store

The CyVerse Data Store presents files for HTTP access via the following URL prefix: **https://de.iplantcollaborative.org/anon-files/**

Based on this, the URLs to access our BAM file + BAM-index will be as follows:

```
https://de.iplantcollaborative.org/anon-files/iplant/home/vivek/share/drought_control_2.mm.sorted.bam
https://de.iplantcollaborative.org/anon-files/iplant/home/vivek/share/drought_control_2.mm.sorted.bam.bai
```

+ **Step 6**: Temporarily load the files and view on the Araport JBrowse instance
	+ Visit Araport JBrowse: [https://apps.araport.org/jbrowse-1.x.x/?data=sandbox-data](https://apps.araport.org/jbrowse-1.x.x/?data=sandbox-data)

	+ Navigate to the ***File*** menu and choose the ***Open track file or URL*** option.  
	![JBrowse File Menu](assets/jbrowse-file-menu.png)  

	+ Copy and paste the anonymous access URLs into the ***Remote URLs - one per line*** text box. Once JBrowse recognizes valid URLs, the ***Files and URLs*** panel (located in the middle) will be updated, and simultaneously the ***New tracks*** panel (located at the bottom) updates with a new track entry showing an auto-populated track label, track glyph type and controls for advanced configuration.  
	![JBrowse Load Remote File by URL](assets/jbrowse-load-remote-bam.png)  
	You can repeat the above steps multiple times to add one or more files of interest.

	+ Once all files have been staged, either choose ***Open Immediately*** to see the data promptly after clicking the **Open** button or choose ***Add to tracks*** to populate the track selector on the left hand side of the JBrowse window with a list of remotely loaded resources (it will appear at the top of the list, under the category named ***Local tracks***).  

		***Please note***: Any tracks loaded using the method described above are only available in that session. When the browser window is refreshed or a new instance/session is opened up in an alternate window/tab, the original set of remote tracks will not be carried over.

+ **Step 7**: Set up a persistent track in the Araport JBrowse instance
	+ In order to ensure that your tracks persist and can be shared with the broader community, the Araport team can add your track(s) to the manifest of currently available tracks on the Araport JBrowse instance.

	+ Prepare a JBrowse compatible config file referencing the BAM files, as shown below. In the configuration snippet, modify the following attributes:
		- `key`: Brief description of your track data.
		- `urlTemplate`: the path to your BAM file on the CyVerse Data Store.

	```
[tracks.drought_control_2_mm]
storeClass  = JBrowse/Store/SeqFeature/BAM
type        = JBrowse/View/Track/Alignments2
category    = Community Data Tracks
key         = Arabidopsis seedling RNA-seq reads (Loraine, A. E. et al., 2013)
urlTemplate = https://de.iplantcollaborative.org/anon-files/iplant/home/vivek/share/drought_control_2.mm.sorted.bam
	```  

	+ Push the config file into the **CyVerse Data Store** and change permissions to enable `anonymous` access

	```
#### transfer local file onto the remote CyVerse data store directory
$ ls *.conf
Athaliana_pollen_juncs_Loraine_et_al_2013.conf
$ icd /iplant/home/vivek/share
$ iput Athaliana_pollen_juncs_Loraine_et_al_2013.conf
$ ichmod read anonymous Athaliana_pollen_juncs_Loraine_et_al_2013.conf
$ ils
	drought_control_2.mm.sorted.bam
	drought_control_2.mm.sorted.bam.bai
	drought_control_2_mm.conf
```

	+ Share the path to your track config file via the [Araport Contact Us Form](https://www.araport.org/contact-us/) or via email to <mailto:araport@jcvi.org>. For example, in this case, the URL to the track config file would be:
	<https://de.iplantcollaborative.org/anon-files/iplant/home/vivek/share/drought_control_2_mm.conf>

	+ The Araport team will review the track configuration and populate into the persistent track store, ready for viewing by the public, as seen below:  	
	![JBrowse Remote Track Loaded - Visible in TrackList](assets/jbrowse-remote-bam-track-loaded.png)
