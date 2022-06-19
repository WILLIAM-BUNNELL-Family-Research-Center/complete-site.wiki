
All these tools will run on Linux as well as Windows. You could try to download the free community edition of IBM DB2 V11.5.7 database from the IBM Website at this link:

https://www.ibm.com/account/reg/us-en/signup?formid=urx-33669

You just have to set up a no cost account with IBM that gives you access to the free developer version of most of their products and more importantly all the technical information needed to use it.. The community edition is limited to using 16 GB of memory but that is 100 times more than needed. If you can get this installed, I will send you some scripts that create the database properly and another that loads all the data from the IXF files I sent you earlier. You can have the database created and loaded in under 10 minutes.

You can then download the Websphere Liberty Server - developers edition from the following link:

https://www.ibm.com/support/pages/websphere-liberty-developers?mhsrc=ibmsearch_a&mhq=Liberty%20download

This page also has a link to the latest version of Eclipse for Enterprise Java Developers. Once installed, you can use Eclipse to install the WebSphere Liberty Plugin tools (free).. When you get that far I will just send you a copy of my current eclipse workspace that is already configured for Websphere Liberty as a test server.

Try this link to download the database files and definitions. Also included are the Eclipse workspace and some files to the Liberty server.

https://1drv.ms/u/s!AvOhZTvGZ5_mj1rgciX8nGbhbD3l?e=dK9REC

Here are some steps to get started.

1. Open a DB2 command window. Use comment db2 create database GEN on (drive or path).
2. Connect to new database using db2 connect to GEN  user db2admin using db2admin
3. In the same command window run the following DB2 script as follows: **db2 -tvf CreateGENDB.db2**
4. Disconnect from the database using db2 connect reset
5. Create Stored Procedures using the following commands:
* db2batch -d GEN -a db2admin/db2admin -l @ -f CreateSchema.db
* db2batch -d GEN -a db2admin/db2admin -l @ -f DropSchema.db
* db2batch -d GEN -a db2admin/db2admin -l @ -f TraceLine.db2TMP6

Next you need to load the data. In the same command window, change directory to the folder with the ixf files and load the data with command: **db2batch -d GEN -a db2admin/db2admin -f Load.db2**

To complete the setup of the Liberty Server:

1. If you have not created a server instance go to the bin directory and use command **server create localserver**
2. Add the directory resources under the wlp/usr/servers/localserver directory.
3. Place the files server.env, server.xml and GeneratedSSLInclude.xml in directory /wlp/usr/server/localserver
4. Replace the contents of /wlp/usr/shared with the shared directory in the download.
5. Change the stanza in the server.xml file reading <variable name="DB2_JCC_DRIVER PATH"" to point to your Db2 installation java library. This is the folder that contains db2jcc4.jar

You should then be ready to open the eclipse workspace. You may need to adjust the location of the Liberty Server runtime directory to begin testing.

