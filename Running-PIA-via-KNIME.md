PIA is tested to run with KNIME 2.7.2. If you know, that it runs on a later version, please inform us.

## Setup
To run PIA in KNIME, download the KNIME nodes (gkn_de.mpc.pia_VERSION.jar) from the [releases page](https://github.com/mpc-bioinformatics/pia/releases) or create them yourself. For the latter you need the [GenericKnimeNodes](https://github.com/genericworkflownodes/GenericKnimeNodes). Copy the jar file containing the KNIME nodes into the KNIME dropin folder and restart KNIME. You also need the jar file for the GenericKnimeNodes in the dropins folder. These you either need to build yourself (please see the [github pages of GKN](https://github.com/genericworkflownodes/GenericKnimeNodes) for how to compile them), or you install them alongside the OpenMS nodes as explained on the [OpenMS 1.10 release page](http://open-ms.sourceforge.net/openms-1-10-released/).

If all went good, you will see the [[PIA octopus|Why is PIA an octopus?]] on the splash screen of KNIME and you will find the PIA nodes under "Community Nodes".

Before the first run, you need to connect the PIA nodes to executables. These are the Java runtimes for **all** nodes (i.e. `/usr/bin/java` or `C:\Program Files (x86)\Java\jre7\bin\java.exe`, under windows you can also use the Java runtime shipped with KNIME  found in `PATH_TO_KNIME\jre\bin\java.exe`).

Additionally you need a compiled version of PIA with its dependencies (also downloadable on the [releases page](https://github.com/mpc-bioinformatics/pia/releases), the tar.gz file which is NOT the source code). In **every PIA node** you use, you have to set the `classpath` in the advanced parameters to the location of the "pia.jar" file. Apologies for these inconveniences, but we are working on an easier solution. another param, which should be checked for each node, is the maximal allowed memory. This is set in the `vmsettings` param by e.g. "-Xmx8G" allowing 8G of RAM.


## Compiling search results into a PIA-XML file
To compile search results into a PIA-XML file, simply use the `PIACompiler` node (found in PIA/general). If your searches are already done, the node needs a GenericKnimeNodes/IO `InputFile(s)` for input and either a `OutputFile` or `OutputFolder` as shown in the picture below, or direct pipelining into another node.

![PIACompiler with files from prior searches](KNIME_compiler.png)

You can also connect the output of searches performed by OpenMS. For this use the output of `PeptideIndexer` nodes as the input to the `PIACompiler` node. The following picture shows such a workflow, performing an X!Tandem and a Mascot search and combining the results into one PIA-XML file.

![PIACompiler with files from OpenMS workflow](KNIME_compiler_openms.png)

As a side-node, you could also merge already performed searches with searches from an OpenMS workflow.


## Creating a pipeline
In this step a [[parameters XML file]] is created, which later will be applied to the PIA compilation.
