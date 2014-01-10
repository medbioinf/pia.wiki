This description assumes you are used to call Java application via the command line and have knowledge about the classpath of your Java VM.

To run PIA, some [[dependencies|Dependencies]] are needed. Please make sure, you have these in your classpath. If you downloaded a binary package of PIA, the dependencies are included as JARs.

For the following methods to call PIA, make sure to allow a big enough amount of memory with the Java argument -Xmx, e.g.
>java -Xmx6G -jar pia.jar ...

## Running PIA via the command line
Compiling files into PIA XML:
>java -cp pia.jar de.mpc.pia.intermediate.compiler.PIACompiler -infile /path/to/searchengine/result [-infile /path/to/searchengine/result2...] -name "name of compilation" -outfile /path/to/compilation.pia.xml

Running an analysis with prior defined [[parameterfile XML]]:
> java -jar pia.jar -infile /path/to/compilation.pia.xml -paramFile /path/to/pia_pipeline.xml -psmExport /path/to/export-psms.mzTab mzTab

This example exports on the PSM level into mzTab.

## Command line parameters
