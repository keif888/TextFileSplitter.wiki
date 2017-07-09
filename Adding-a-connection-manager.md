When you first open the component, it will look like this:

[[https://github.com/keif888/TextFileSplitter/blob/master/DocoImages/TFS_Initial.png|alt=Initial View of TextFileSplitter]]

At this point you will drop down the Connection Manager, and select New Connection.  You may see more connections here, if your SSIS package already has file connections defined.

[[https://github.com/keif888/TextFileSplitter/blob/master/DocoImages/TFS_NewConnection1.png|alt=Selecting a new connection]]

This will open the Flat File Connection manager, (standard SSIS component), to allow you to define the new connection.
Setup this as is correct for your source file.

[[https://github.com/keif888/TextFileSplitter/blob/master/DocoImages/TFS_NewConnection2.png|alt=Setting the file that is to be read]]

Set the column delimiter as per your source file, and then change the columns that are defined.
Unless you have extra always there columns in the source, then you should only set up two columns.
The Type and Data Columns.

[[https://github.com/keif888/TextFileSplitter/blob/master/DocoImages/TFS_NewConnection3.png|alt=Setup Type and Data columns]]

When you hit Ok, the Column Delimiter and Text Delimiter settings from the connection manager you just setup, will be updated in TextFileSplitter.
The following screen shot shows the view after the Preview button has been hit.

[[https://github.com/keif888/TextFileSplitter/blob/master/DocoImages/TFS_NewConnection4.png|alt=Preview the output from a configured connection]]


