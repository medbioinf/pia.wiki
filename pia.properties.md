The `pia.properties` file has the following entries. You should change it according to your server settings.

|property                | default       | description
|------------------------|---------------|---------------------------
| nr_threads             | 0             | the number of threads PIA may use maximally, 0 means as many as cores available
| data_path              | /opt/pia/data | the path to the (generated) PIA XML files
| tmp_path               | /tmp/         | path to temporary files
| mascot_server          | mascotmaster  | the IP or DNS name for the mascot server (if any)
| mascot_path            | mascot        | the path on the mascot server, for direct download the `http://mascot_server/mascot_path/x-cgi/ms-status.exe` should be accessible
| psmviewer_rows         | 50            | number of rows per page shown in PSMViewer
| peptideviewer_rows     | 50            | number of rows per page shown in PeptideViewer
| proteinviewer_rows     | 50            | number of rows per page shown in ProteinViewer