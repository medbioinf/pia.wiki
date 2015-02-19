PIA requires the following dependencies to be in the Java classpath (tested Versions in parenthesis):
* [Apache commons-cli](http://commons.apache.org/proper/commons-cli/) (1.2)
* [Google guava-libraries](https://code.google.com/p/guava-libraries/) (13.0.1)
* [jmzidentml](https://code.google.com/p/jmzidentml/) (1.1.3)
* [jmzTab](https://code.google.com/p/mztab/) (jmztab-modular-model 3.0.0)
* [Apache log4j](https://logging.apache.org/log4j/1.2/index.html) (1.2.17)
* [mascotdatfile](https://code.google.com/p/mascotdatfile/) (3.4.9)
* [OboEdit](http://sourceforge.net/projects/geneontology/files/OBO-Edit%202%20%5BLatest%20versions%5D/OBO-Edit%202.1.0/) (2.1.0)
* [X!Tandem Parser](https://code.google.com/p/xtandem-parser/) (1.5.3)
* PDLibrary (Only needed for parsing MSF files. There is no download source, please download a current release of PIA, which contains the library.)

For the PIA web interface, the following additional dependencies are needed:
* JSF (Tested with Mojarra 2.1.19, which is recommended for RichFaces)
* JSTL (1.2)
* RichFaces (4.3.2)

If you want to be able to see the visualizations of the PIA trees, i.e. the structure of the PSMs, peptides and proteins/accessions, you need dot/graphviz (http://www.graphviz.org/), which is accessible by the web server.

Please contact us, if PIA should not run, despite all dependencies listed here are satisfied.