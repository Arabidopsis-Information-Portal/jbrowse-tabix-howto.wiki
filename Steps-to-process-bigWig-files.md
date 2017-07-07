#### Steps

The steps below, outlines the procedure followed to process, store and visualize a community-generated dataset (bigWig format) via the Araport JBrowse genome browser instance. In this example, we are going to work a bigWig file representing *Arabidopsis thaliana* AGO3 seedling miRNA-seq mapped to the TAIR10 genome build (Liu, X. et a., 2016).

Original Data File: <ftp://ftp.ncbi.nlm.nih.gov/geo/samples/GSM2066nnn/GSM2066569/suppl/GSM2066569_AGO3_IP.bw>  
About the data: <http://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM2066569>

+ **Step 1**: Validate the bigWig file.
    + Make sure that the reference sequence identifiers are of the form: `Chr[1-5CM]`

```
	### download the file
	### run `bigWigInfo` on the file to check validity of data
	$ wget ftp://ftp.ncbi.nlm.nih.gov/geo/samples/GSM2066nnn/GSM2066569/suppl/GSM2066569_AGO3_IP.bw
	$ bigWigInfo GSM2066569_AGO3_IP.bw -chroms
	version: 4
	isCompressed: yes
	isSwapped: 0
	primaryDataSize: 66,187,985
	primaryIndexSize: 882,728
	zoomLevels: 10
	chromCount: 5
		Chr1 0 30427671
		Chr2 1 19698289
		Chr3 2 23459830
		Chr4 3 18585056
		Chr5 4 26975502
	basesCovered: 27,990,806
	mean: 12.814100
	min: 0.180000
	max: 10557.049805
	std: 88.852268
```

+ **Step 2**: Connect to the CyVerse Data Store via iCommands, [instructions available here](Connect-to-CyVerse-Data-Store-via-iCommands).

+ **Step 3**: Push the bigWig file into the CyVerse Data Store and change permissions to enable `anonymous` access.

```
	#### transfer local file onto the remote CyVerse data store directory
	$ ls *bw
	GSM2066569_AGO3_IP.bw
	$ imkdir share
	$ icd share
	$ iput -V GSM2066569_AGO3_IP.bw
	$ ils
	/iplant/home/vivek/share:
		GSM2066569_AGO3_IP.bw
	#### change permissions on folder(s)/file(s) to allow `anonymous` access
	$ ichmod -rV read anonymous /iplant/home/vivek/share
```
+ **Step 4**: Prepare anonymous access URLs for files uploaded to CyVerse Data Store

The CyVerse Data Store presents files for HTTP access via the following URL prefix: **https://de.cyverse.org/anon-files/**

Based on this, the URL to access our bigWig file will be as follows:

```
https://de.cyverse.org/anon-files/iplant/home/vivek/share/GSM2066569_AGO3_IP.bw
```

+ **Step 5**: Temporarily load the file and view on the Araport JBrowse instance
	+ Visit Araport JBrowse: [https://apps.araport.org/jbrowse-1.x.x/?data=sandbox-data](https://apps.araport.org/jbrowse-1.x.x/?data=sandbox-data)

	+ Navigate to the ***File*** menu and choose the ***Open track file or URL*** option.  
	![JBrowse File Menu](../assets/jbrowse-file-menu.png)  

	+ Copy and paste the anonymous access URL into the ***Remote URLs - one per line*** text box. Once JBrowse recognizes valid URL, the ***Files and URLs*** panel (located in the middle) will be updated, and simultaneously the ***New tracks*** panel (located at the bottom) updates with a new track entry showing an auto-populated track label, track glyph type and controls for advanced configuration.  
	![JBrowse Load Remote File by URL](../assets/jbrowse-load-remote-bigwig.png)  
	You can repeat the above steps multiple times to add one or more files of interest.

	+ Once all files have been staged, either choose ***Open Immediately*** to see the data promptly after clicking the **Open** button or choose ***Add to tracks*** to populate the track selector on the left hand side of the JBrowse window with a list of remotely loaded resources (it will appear at the top of the list, under the category named ***Local tracks***).  

		***Please note***: Any tracks loaded using the method described above are only available in that session. When the browser window is refreshed or a new instance/session is opened up in an alternate window/tab, the original set of remote tracks will not be carried over.

+ **Step 6**: Set up a persistent track in the Araport JBrowse instance
	+ In order to ensure that your tracks persist and can be shared with the broader community, the Araport team can add your track(s) to the manifest of currently available tracks on the Araport JBrowse instance.

	+ Prepare a JBrowse compatible config file referencing the bigWig file, as shown below. In the configuration snippet, modify the following attributes:
		- `key`: Brief description of your track data.
		- `urlTemplate`: the path to your bigWig file on the CyVerse Data Store.
    	- `autoscale`: by default, it is set to `local` (preferred), can be adjusted to use `global` scaling.

	```
		[tracks.GSM2066569_AGO3_IP]
		storeClass  = JBrowse/Store/SeqFeature/BigWig
		type        = JBrowse/View/Track/Wiggle/XYPlot
		autoscale   = local
		category    = Community Data Tracks
		key         = AGO3 seedling miRNA-seq GEO:GSM2066569 (Liu, X. et al., 2016)
		urlTemplate = https://de.cyverse.org/anon-files/iplant/home/vivek/share/GSM2066569_AGO3_IP.bw
	```  

	+ Push the config file into the **CyVerse Data Store** and change permissions to enable `anonymous` access

	```
	#### transfer local file onto the remote CyVerse data store directory
	$ ls *.conf
	GSM2066569_AGO3_IP.conf
	$ icd /iplant/home/vivek/share
	$ iput GSM2066569_AGO3_IP.conf
	$ ichmod read anonymous GSM2066569_AGO3_IP.conf
	$ ils
		GSM2066569_AGO3_IP.bw
		GSM2066569_AGO3_IP.conf
	```

	+ Share the path to your track config file via the [Araport Contact Us Form](https://www.araport.org/contact-us/) or via email to <mailto:araport@jcvi.org>. For example, in this case, the URL to the track config file would be:
	<https://de.cyverse.org/anon-files/iplant/home/vivek/share/GSM2066569_AGO3_IP.conf>

	+ The Araport team will review the track configuration and populate into the persistent track store, ready for viewing by the public, as seen below:  	
	![JBrowse Remote Track Loaded - Visible in TrackList](../assets/jbrowse-remote-bigwig-track-loaded.png)
