The problems described here only concern the web interface (especially seen with tomcat), not the command line or KNIME.

Loading and unloading of the currently needed JDBC drivers for SQLite is a problem in tomcat. The easiest way is not to reload the web application but to restart the whole server.

An alternative seems to put the required jar into tomcat's shared library folder and the required .so respectively .dll into tomcat's shared bin folder. But this did not work for me.
