#### Requirements

+ Familiarity with the Unix command line
+ *CyVerse* User Account: <https://user.cyverse.org/register/>
+ [HTSlib](http://www.htslib.org/download/) package, containing `bgzip` and `tabix` executables: Download latest release of HTSlib from <https://github.com/samtools/htslib/releases/latest>

```
	#### download, extract and build the package
	#### add folder to PATH
	$ wget https://github.com/samtools/htslib/releases/download/1.3.1/htslib-1.3.1.tar.bz2
	$ tar jxvf htslib-1.3.1.tar.bz2
	$ cd htslib-1.3.1
	$ make
	$ export PATH=$PWD/htslib-1.3.1:$PATH
```

+ [SAMtools](http://www.htslib.org/download/) package to sort and index SAM/BAM format files: Download latest release of SAMtools from <https://github.com/samtools/samtools/releases/latest/>

```
	#### download, extract and build the package
	#### add folder to PATH
	$ wget https://github.com/samtools/samtools/releases/download/1.3.1/samtools-1.3.1.tar.bz2
	$ tar jxvf samtools-1.3.1.tar.bz2
	$ cd samtools-1.3.1
	$ make
	$ export PATH=$PWD/samtools-1.3.1:$PATH
```

+ [Genometools](http://genometools.org/) package to pre-process GFF3 file for tabix compatibility: Download latest release from <http://genometools.org/pub/binary_distributions>

```
	#### download and extract the package
	#### then, add folder(s) to PATH and LD_LIBRARY_PATH
	$ wget http://genometools.org/pub/binary_distributions/gt-1.5.8-Linux_x86_64-64bit-barebone.tar.gz
	$ tar zxvf gt-1.5.8-Linux_x86_64-64bit-barebone.tar.gz
	$ export PATH=$PWD/gt-1.5.8-Linux_x86_64-64bit-barebone/bin:$PATH
	$ export LD_LIBRARY_PATH=$PWD/gt-1.5.8-Linux_x86_64-64bit-barebone/lib:$LD_LIBRARY_PATH
```
+ [vcftools](https://vcftools.github.io/) package to pre-process VCF file(s) for tabix compatibility: Download latest release from <https://vcftools.github.io/downloads.html>, and follow the installation instructions outlined here: <https://vcftools.github.io/examples.html>

+ [icommands](https://docs.irods.org/master/icommands/user/): Collection of commands for Unix systems that are used to interact with the CyVerse Data Store. Download the relevant package from <https://pods.iplantcollaborative.org/wiki/x/wIpm>

```
	#### download and extract the package
	#### then, add folder to PATH
	$ wget https://pods.iplantcollaborative.org/wiki/download/attachments/6720192/icommands-3.3.1-linux-autobuf.tgz
	$ export PATH=$PWD/icommands-3.3.1-linux-autobuf/bin:$PATH
```

+ [JBrowse v1.x.x `master`](https://github.com/GMOD/jbrowse/releases): The bleeding-edge code of JBrowse v1.x.x `master branch` is required, since it enables support for *{GFF3,BED,VCF}Tabix* indexed genomic feature format files.
