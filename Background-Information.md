#### Background information

+ [GFF3](http://www.sequenceontology.org/gff3.shtml): *Generic Feature Format Version 3* is a 9-column TAB-delimited text file format used to represent genomic features, allowing for hierarchical grouping of features, with feature types based on a controlled vocabulary called [Sequence Ontology (SO)](http://www.sequenceontology.org/gff3.shtml). The coordinate system is [1-based](https://www.biostars.org/p/84686/).

+ [BED](https://genome.ucsc.edu/FAQ/FAQformat.html#format1): *Browser Extensible Data* format is a 12-column TAB-delimited text file format used to represent genomic features, developed by UCSC. The coordinate system is [0-based](https://www.biostars.org/p/84686/).

+ [VCF](http://samtools.github.io/hts-specs/VCFv4.1.pdf): *Variant Call Format* is a TAB-delimited text file format (most likely stored in a compressed manner), which contains meta-information lines, a header line, and then data lines each containing information about a position in the genome. The coordinate system is [1-based](https://www.biostars.org/p/84686/).

+ [tabix](http://www.htslib.org/doc/tabix.html): `tabix` is a generic indexing tool for TAB-delimited genomic feature files like GFF3, VCF, BED, etc.  
    - Depends on the `bgzip` Block compression/decompression utility

+ [SAM](http://www.htslib.org/doc/sam.html): *Sequence Alignment/Map file format* is a TAB-delimited text file format to represent and store sequence data, it alignment to a reference and the quality scores. SAM format data is often compressed and stored as a BAM format file (with an accompanying BAI index file). To coordinate system is [1-based](https://www.biostars.org/p/84686/).

+ [bigWig](https://genome.ucsc.edu/goldenpath/help/bigWig.html): The bigWig format is for display of dense, continuous data that will be displayed as a graph. BigWig files are created initially from [wiggle](https://genome.ucsc.edu/goldenpath/help/wiggle.html) (wig) type files, using the program `wigToBigWig`.

+ [CyVerse](http://www.cyverse.org): An NSF-funded, community-driven, cyber-infrastructure initiative providing access to powerful computational infrastructure to scientist in the form of high performance computing and storage systems. The *CyVerse Data Store* is a cloud-based storage system that enables researchers to store and share data related to their research.

* [JBrowse](http://gmod.org/wiki/JBrowse): Fast, scalable, customizable, client-side genome browser with a fully dynamic AJAX interface.
