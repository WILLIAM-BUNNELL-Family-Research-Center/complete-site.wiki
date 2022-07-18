# Introduction

This repository contains the documentation to create the http://www.williambunnellfamily.org/ site originally created by Claude Bunnell.  It is free and contains about 40,000 Bonnell/Bunnell/Burnell/etc individuals.

With Claude's passing this is being done to preserve this information and hopefully share it with future generations.  More background information can be found at https://www.bunnellfamily.com/ 

Steven Bunnell updated the site to use a more modern tech stack.

# Building the site from scratch

All the tools used will run on Linux as well as Windows.  To start the setup steps are manual.

## Environment 

There are many ways this could be done.  

* First we start with a Mac
* Create a VMware Fusion Player Personal Use License - [VMware Fusion Player – Personal Use License](https://customerconnect.vmware.com/web/vmware/evalcenter?p=fusion-player-personal)
* Install VMware Fusion Player

* Create Redhat Developers Account [https://sso.redhat.com/auth/realms/redhat-external/protocol/openid-connect/registrations?client_id=rhd-web&redirect_uri=https%3A%2F%2Fdevelopers.redhat.com](Create a Red Hat account)
* Download rhel-8.6-x86_64-dvd.iso

* Run VMware fusion > New 
* Drag rhel-8.6-x86_64-dvd.iso to install
* Continue
* Check Use Easy Install
* Account Name:
* Password:
* Check Make your home folder accessible to the virtual machine
* The virtual machine can Read & Write
* Virtual Machine > Hard Disk (NVMe) 
* Set Disk size to 100GB 
* Continue

## IBM DB2 Free Community Edition

You could try to download the free community edition of IBM DB2 V11.5.7 database from the IBM Website at this link:

https://www.ibm.com/account/reg/us-en/signup?formid=urx-33669

You just have to set up a no cost account with IBM that gives you access to the free developer version of most of their products and more importantly all the technical information needed to use it.. The community edition is limited to using 16 GB of memory but that is 100 times more than needed. If you can get this installed, I will send you some scripts that create the database properly and another that loads all the data from the IXF files I sent you earlier. You can have the database created and loaded in under 10 minutes.

## Websphere Liberty Server

You can then download the Websphere Liberty Server - developers edition from the following link:

https://www.ibm.com/support/pages/websphere-liberty-developers?mhsrc=ibmsearch_a&mhq=Liberty%20download

This page also has a link to the latest version of Eclipse for Enterprise Java Developers. Once installed, you can use Eclipse to install the WebSphere Liberty Plugin tools (free).. When you get that far I will just send you a copy of my current eclipse workspace that is already configured for Websphere Liberty as a test server.

===
tar xvzf Shared/PACKAGES/eclipse-jee-2021-09-R-linux-gtk-x86_64.tar.gz
./eclipse
Workspace: /home/dbonnell/bunnell/eclipse-workspace

https://hantsy.github.io/jakartaee8-starter-boilerplate/03run-openliberty-eclipse.html

Follow the following steps to install Open Liberty Developer Tools plugin into Eclipse IDE.

Open Eclipse Marketplace from Help-> Eclipse Marketplace menu.
Type Liberty in the search box and hit Enter to search it.
In the result list, find IBM Liberty Developer Tools , then click Install button to start the installation.
After it is installed, restart Eclipse IDE to apply the plugin.


[Launch Eclipse Marketplace](https://www.ibm.com/support/pages/websphere-liberty-developers?mhsrc=ibmsearch_a&mhq=Liberty%20download)

Installing from within Eclipse
To install WebSphere Liberty using Eclipse:

Open the Servers view in Eclipse (if not visible in the menu select Window > View > Others then enter servers in the Show View dialog and click OK.
Right click in the servers view.
Click New > Server
Select IBM > Liberty Server and click Next. If this option is not visible install the WebSphere Developer Tools using the instructions below.
Select the Install from an archive or a repository radio button and click Next.
Enter a file path into the destination path field.
Select the Download and install a new runtime environment from ibm.com radio button.
Select a Liberty Runtime install from the list.
Click Next on this screen and the next.
Accept the license agreement.
Click Finish.



WebSphere Liberty for developers
https://www.ibm.com/support/pages/websphere-liberty-developers?mhsrc=ibmsearch_a&mhq=Liberty%20download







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
  db2batch -d GEN -f /tmp/TMPMM.tbl
  db2batch -d GEN -f /tmp/TMPMMSS.tbl
  db2batch -d GEN -f /tmp/TMPNN.tbl

  db2batch -d GEN -a db2admin/db2admin -l @ -f TraceLine.db2

  db2 -tvf /tmp/Load.db2


Next you need to load the data. In the same command window, change directory to the folder with the ixf files and load the data with command: **db2batch -d GEN -a db2admin/db2admin -f Load.db2**

To complete the setup of the Liberty Server:

1. If you have not created a server instance go to the bin directory and use command **server create localserver**
2. Add the directory resources under the wlp/usr/servers/localserver directory.
3. Place the files server.env, server.xml and GeneratedSSLInclude.xml in directory /wlp/usr/server/localserver
4. Replace the contents of /wlp/usr/shared with the shared directory in the download.
5. Change the stanza in the server.xml file reading <variable name="DB2_JCC_DRIVER PATH"" to point to your Db2 installation java library. This is the folder that contains db2jcc4.jar

You should then be ready to open the eclipse workspace. You may need to adjust the location of the Liberty Server runtime directory to begin testing.

Installing the Db2 server by using the Db2 Setup wizard (Linux and UNIX)
https://www.ibm.com/docs/en/db2/11.5?topic=idds-installing-db2-servers-by-using-db2-setup-wizard-linux-unix

./dbsetup
New Install
DB2 Version 11.5.7.0 Server Editions
Next
Directory: /opt/ibm/db2/V11.5
Install: Typical
Create Instance: selected
Agree to Terms

Instance Owner
Username: dbinst1
Use default UID: selected
Groupname: db2iadm1
Use default GID: selected
passwd: 
Home directory: /home/db2inst1

Fenced User
Username: db2fenc1
Use default GID
Group name: db2adm1
Use default GID
Password
Home dir: /home/db2fenc1

Install and save in response file: /root/db2server.rsp

Finish

/tmp/db2setup.log
/tmp/db2setup.err

Post Install Steps

The start using DB2 you need to logon usin a valid user ID such as db2inst1
db2inst1 on port 25010

/opt/ibm/db2/V11.5/bin/db2val

`[root@localhost server_dec]# /opt/ibm/db2/V11.5/bin/db2val`
`DBI1379I  The db2val command is running. This can take several minutes.`

`DBI1335I  Installation file validation for the DB2 copy installed at`
      `/opt/ibm/db2/V11.5 was successful.`

`DBI1343I  The db2val command completed successfully. For details, see`
      `the log file /tmp/db2val-220703_002831.log.`



First steps db2fs