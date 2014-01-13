To run PIAs web interface, you need to have a running Java webserver (e.g. Tomcat, not tested but should also run on Glassfish). Simply deploy the pia.war on your webserver and edit the [[pia.properties]] file in PIA/config/. Read [[here|Set up a PIA webserver]] how to set up a webserver.

## Compiling a PIA XML
To start a new analysis, you need to compile the search results of one or more search engine runs. To do so, click on the "New Project" button which appears always on the top anywhere in the web interface.

The "New Project" site presents you with the opportunity to enter a name for the new compilation and lets you upload search engine files. The name of the new compilation is only used for the user and can be anything you like.

Via "Add local file" you can upload any [[supported search engine result|Supported search engine results]] file. After adding your files with the file browser click on "Upload" to start the upload process. After the upload completes, your files will be listed on the left. Here you can give each file a name for easier usage during the analysis. The type of the file will be guessed during upload. If the guessed type differs from the original type, please set it to the correct value.

If all your files are uploaded and you double checked all names and types, click on "Start compilation" to start the compilation process. This may take some time, depending on the number and complexity of PSMs in the result files.

## Analysing a compilation