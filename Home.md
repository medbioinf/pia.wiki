Welcome to the PIA-Wiki.

To run PIA, some [[dependencies|Dependencies]] are needed.

For all of the following methods to call PIA, make sure to allow a big enough amount of memory with the Java argument -Xmx, e.g.
>java -Xmx6G -jar pia.jar ...

## Running PIA via the command line
Compiling files into PIA XML:
>java -cp pia.jar de.mpc.pia.intermediate.compiler.PIACompiler -infile /path/to/searchengine/result [-infile /path/to/searchengine/result2...] -name "name of compilation" -outfile /path/to/compilation.pia.xml

Running an analysis with prior defined [[parameterfile XML]]:
> java -jar pia.jar -infile /path/to/compilation.pia.xml -paramFile /path/to/pia_pipeline.xml -psmExport /path/to/export-psms.mzTab mzTab

This example exports on the PSM level to mzTab.
Further instruction to come under [[PIA command line]].


## Running PIA via the web interface
To run PIAs web interface, you need to have a running Java webserver (e.g. Tomcat, not tested on Glassfish).
Deploy the pia.war on your webserver and edit the [[pia.properties]] file in PIA/config/.


## Runing PIA via KNIME
To run PIA in KNIME, download the [[KNIME nodes]] (or create them yourself, for this you need the [GenericKnimeNodes](https://github.com/genericworkflownodes/GenericKnimeNodes). Copy the files of the KNIME nodes into the KNIME dropin folder and restart KNIME.