#### Steps

The steps below, outlines the procedure followed to process, store and visualize a community-generated dataset (VCF format) via the Araport JBrowse genome browser instance. In this example, we are going to work a VCF file representing *Arabidopsis thaliana* germline variations from current EnsemblGenomes release-31, including the consequence of the variations on the transcriptome, as called by the Ensembl variation consequence pipeline.

Original Data File: <ftp://ftp.ensemblgenomes.org/pub/plants/release-31/vcf/arabidopsis_thaliana/arabidopsis_thaliana.incl_consequences.vcf.gz>  
About the data: <ftp://ftp.ensemblgenomes.org/pub/plants/release-31/vcf/arabidopsis_thaliana/README>

+ **Step 1**: Pre-process the VCF file.
    + Make sure that the features in the VCF file are sorted by chromosome start coordinates.
    + Make sure that the reference sequence identifiers are of the form: `Chr[1-5CM]`

	In this situation, the original VCF file is gzip-compressed. We will uncompress the file and re-compressed with `bgzip` before indexing.

	```
### download then unzip the file
### finally, sort the file according to chromosome coordinates
$ wget ftp://ftp.ensemblgenomes.org/pub/plants/release-31/vcf/arabidopsis_thaliana/arabidopsis_thaliana.incl_consequences.vcf.gz
$ gunzip arabidopsis_thaliana.incl_consequences.vcf.gz
$ vcf-sort arabidopsis_thaliana.incl_consequences.vcf \
	| sed -r "s/^([1-5CM])/Chr\1/g" \
	> arabidopsis_thaliana.incl_consequences.sorted.vcf
	```	

+ **Step 2**: Compress and index the VCF.

	```
#### compress the VCF file using bgzip
#### then, index the VCF using tabix
$ bgzip arabidopsis_thaliana.incl_consequences.sorted.vcf
$ ls
arabidopsis_thaliana.incl_consequences.sorted.vcf   arabidopsis_thaliana.incl_consequences.sorted.vcf.gz
$ tabix -p vcf arabidopsis_thaliana.incl_consequences.sorted.vcf.gz
	```

+ **Step 3**: Connect to the CyVerse Data Store via iCommands, [instructions available here](Connect-to-CyVerse-Data-Store-via-iCommands).

+ **Step 4**: Push the `tabix`-indexed VCF into the CyVerse Data Store and change permissions to enable `anonymous` access.

	```
#### transfer local file onto the remote CyVerse data store directory
$ ls *gz*
arabidopsis_thaliana.incl_consequences.sorted.vcf.gz   arabidopsis_thaliana.incl_consequences.sorted.vcf.gz.tbi
$ imkdir share
$ icd share
$ iput -V arabidopsis_thaliana.incl_consequences.sorted.vcf.gz
$ iput -V arabidopsis_thaliana.incl_consequences.sorted.vcf.gz.tbi
$ ils
/iplant/home/vivek/share:
	arabidopsis_thaliana.incl_consequences.sorted.vcf.gz
	arabidopsis_thaliana.incl_consequences.sorted.vcf.gz.tbi
#### change permissions on folder(s)/file(s) to allow `anonymous` access
$ ichmod -rV read anonymous /iplant/home/vivek/share
	```
+ **Step 5**: Prepare anonymous access URLs for files uploaded to CyVerse Data Store

The CyVerse Data Store presents files for HTTP access via the following URL prefix: **https://de.iplantcollaborative.org/anon-files/**

Based on this, the URLs to access our VCF file + Tabix index will be as follows:

```
https://de.iplantcollaborative.org/anon-files/iplant/home/vivek/share/arabidopsis_thaliana.incl_consequences.sorted.vcf.gz
https://de.iplantcollaborative.org/anon-files/iplant/home/vivek/share/arabidopsis_thaliana.incl_consequences.sorted.vcf.gz.tbi
```

+ **Step 6**: Temporarily load the files and view on the Araport JBrowse instance
	+ Visit Araport JBrowse: [https://apps.araport.org/jbrowse-1.x.x/?data=sandbox-data](https://apps.araport.org/jbrowse-1.x.x/?data=sandbox-data)

	+ Navigate to the ***File*** menu and choose the ***Open track file or URL*** option.  
	![JBrowse File Menu](assets/jbrowse-file-menu.png)  

	+ Copy and paste the anonymous access URLs into the ***Remote URLs - one per line*** text box. Once JBrowse recognizes valid URLs, the ***Files and URLs*** panel (located in the middle) will be updated, and simultaneously the ***New tracks*** panel (located at the bottom) updates with a new track entry showing an auto-populated track label, track glyph type and controls for advanced configuration.  
	![JBrowse Load Remote File by URL](assets/jbrowse-load-remote-vcftabix.png)  
	You can repeat the above steps multiple times to add one or more files of interest.

	+ Once all files have been staged, either choose ***Open Immediately*** to see the data promptly after clicking the **Open** button or choose ***Add to tracks*** to populate the track selector on the left hand side of the JBrowse window with a list of remotely loaded resources (it will appear at the top of the list, under the category named ***Local tracks***).  

		***Please note***: Any tracks loaded using the method described above are only available in that session. When the browser window is refreshed or a new instance/session is opened up in an alternate window/tab, the original set of remote tracks will not be carried over.

+ **Step 7**: Set up a persistent track in the Araport JBrowse instance
	+ In order to ensure that your tracks persist and can be shared with the broader community, the Araport team can add your track(s) to the manifest of currently available tracks on the Araport JBrowse instance.

	+ Prepare a JBrowse compatible config file referencing the VCF files, as shown below. In the configuration snippet, modify the following attributes:
		- `key`: Brief description of your track data.
		- `urlTemplate`: the path to your VCF file on the CyVerse Data Store.

	```
[tracks.Athaliana_incl_consequences_Ensembl]
storeClass  = JBrowse/Store/SeqFeature/VCFTabix
type        = JBrowse/View/Track/CanvasFeatures
category    = Community Data Tracks
key         = Arabidopsis germline variations (including consequences)
urlTemplate = https://de.iplantcollaborative.org/anon-files/iplant/home/vivek/share/arabidopsis_thaliana.incl_consequences.sorted.vcf.gz
	```  

	+ Push the config file into the **CyVerse Data Store** and change permissions to enable `anonymous` access

	```
#### transfer local file onto the remote CyVerse data store directory
$ ls *.conf
Athaliana_incl_consequences_Ensembl.conf
$ icd /iplant/home/vivek/share
$ iput Athaliana_incl_consequences_Ensembl.conf
$ ichmod read anonymous Athaliana_incl_consequences_Ensembl.conf
$ ils
	arabidopsis_thaliana.incl_consequences.sorted.vcf.gz
	arabidopsis_thaliana.incl_consequences.sorted.vcf.gz.tbi
	Athaliana_incl_consequences_Ensembl.conf
```

	+ Share the path to your track config file via the [Araport Contact Us Form](https://www.araport.org/contact-us/) or via email to <mailto:araport@jcvi.org>. For example, in this case, the URL to the track config file would be:
	<https://de.iplantcollaborative.org/anon-files/iplant/home/vivek/share/Athaliana_incl_consequences_Ensembl.conf>

	+ The Araport team will review the track configuration and populate into the persistent track store, ready for viewing by the public, as seen below:  	
	![JBrowse Remote Track Loaded - Visible in TrackList](assets/jbrowse-remote-vcf-track-loaded.png)
