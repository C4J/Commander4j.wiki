### Install Database

Commander can work with [[mySQL]], [[MSSQL]] or [[Oracle]] databases. Without going into the specifics of how each database product works the following is a checklist of what needs to be done in order to prepare the database for use with Commander4j.

General recommendations. If we assume that your just wanting to get the application working with the least amount of work then I would recommend installing SQL Server Express for Windows based computers. For MacOS I would recommend mySQL and for Linux you have the choice of mySQL or Oracle. To be accurate most databases will work with most operating systems using Docker these days - but in the interest of simplicity I would use the previous recommendations. Apologies to any Oracle DBA's out there but I would not recommend it unless you have a lot of previous experience.

### [[mySQL]]
 A detailed guide showing how to install mySQL under windows can be found [here](https://dev.mysql.com/doc/mysql-installation-excerpt/8.2/en/).
* Create a database/schema user account for Commander4j to use. 
* Create a user which has the newly created database as it's default schema. 
* Ensure that the new user has sufficient permissions to create tables/indexes/views etc.
* Better to grant too much rather than too little initially.
* Ensure that the database is using TCP/IP (SQL Server).
* Ensure that the database is accepting remote connections (All)
* Ensure that the user is allowed to connect remotely (mySQL)


### [[MS SQL|Microsoft SQL Server]]

 A detailed guide showing how to install MS SQL Server under windows can be found [here](https://learn.microsoft.com/en-us/sql/database-engine/install-windows/install-sql-server?view=sql-server-ver16).
* Enable the TCP/IP communication protocol as it maybe disabled by default.
* Create a database/schema user account for Commander4j to use. 
* Create a user which has the newly created database as it's default schema. 
* Ensure that the new user has sufficient permissions to create tables/indexes/views etc.
* Better to grant too much rather than too little initially.
* Ensure that the database is accepting remote connections (All)
* Check firewall rules allow for connections
* Ensure that the user is allowed to connect remotely (mySQL)

### [[Oracle]]
 A detailed guide showing how to install Oracle under windows can be found [here](https://docs.oracle.com/en/database/oracle/oracle-database/23/install.html).
* Create a database/schema user account for Commander4j to use. 
* Create a user which has the newly created database as it's default schema. 
* Ensure that the new user has sufficient permissions to create tables/indexes/views etc.
* Better to grant too much rather than too little initially.
* Ensure that the database is using TCP/IP (SQL Server).
* Ensure that the database is accepting remote connections (All)
* Check firewall rules allow for connections

### Install Java
* Install Java 17
  Recommend installing the JDK. 

### Install Tomcat 10.x
* Download from [http://tomcat.apache.org/ Apache Tomcat Site]
   Ensure you download the 32/64Bit Windows Service Installer package.

### Install Commander4j
* Obtain the required installation package. 
   This can be downloaded from [http://www.commander4j.com Commander4j Website]
   On a server select the "Full" install option from the setup screen - normally a users PC will require the "Workstation" install.

<img width="364" alt="Install1" src="https://github.com/C4J/Commander4j/assets/20553038/2137479a-1a30-45ea-9bb5-dcd8dd8e8adb">
<br>
Run the appropriate installer for your operating system.
<br><br>
<img width="364" alt="Install2" src="https://github.com/C4J/Commander4j/assets/20553038/84843bac-e41a-4a24-9f8d-73dcd0a83d6a">
<br>
Review and agree the licence agreement.
<br><br>
<img width="364" alt="Install3" src="https://github.com/C4J/Commander4j/assets/20553038/a9163704-23fa-4362-a44d-1f3215b64604">
<br>
Select the install destination.
<br><br>
<img width="364" alt="Install4" src="https://github.com/C4J/Commander4j/assets/20553038/60d59ee1-ea57-40e3-a4a5-d1c06afdad18">
<br>
Choose the appropriate install type. 
Select Full if your installing the main machine (server) which will run the interfaces and select Workstation for every other machine.
<br><br>
<img width="364" alt="Install5" src="https://github.com/C4J/Commander4j/assets/20553038/1d6d26e4-a5f2-436c-99b3-6a37d8fd4cea">
<br>
Amend the name of the folder shortcut if needed. Typically you would change the name if you wanted to install more than one copy of the software on the same computer.
<br><br>
<img width="364" alt="Install6" src="https://github.com/C4J/Commander4j/assets/20553038/163edfb1-2e3e-4e82-8c62-834d714f7864">
<br>
Allow the installer to copy files to the destination.
<br><br>
<img width="364" alt="Install7" src="https://github.com/C4J/Commander4j/assets/20553038/35011ece-9083-45ff-afd7-ba7590c12a1a">
<br>
The software is now installed.
<br><br>

### Configure Commander4j
* Setup Hosts (Database Connections)
  When commander is initially installed you will find a number of dummy database connections are already defined. You may find it easier to amend 
  one of these rather than create a new connection. To manage the database connections you should run [[Setup4j]] from the Commander4j program shortcuts. 

### Configuration

The 1st step is to install and/or identify the database software that you plan to use with Commander4j. As mentioned previously this can be mySQL, Microsoft SQL Server (including SQL Express) or Oracle (including XE).

### Configure Tomcat / Web Application
 Installing the web element of Commander4j is very simple and requires you to copy 2 files from the Commander4j install directory into the Tomcat directory as follows.
 Stop the Apache Tomcat service if it is running.
 Copy the file  b6web.war which will be found in the Commander4j directory into  WebApps subdirectory of the Tomcat installation directory.<br >
 Start the Apache Tomcat Service. 
 You should then notice that the b6web directory has been created under WebApps.
 Now update the list of hosts that the web application can connect to by :-
 Copy (overwrite) the existing hosts file by copying  "Commander4j/xml/hosts/hosts.xml" into "Tomcat/WebApps/b4web/xml/hosts"
 You can now confirm that this is working by opening the url http://servername:8080/b6web/

### Create Commander4j Services
   See [[Commander4j Interface Services Install]]
### Install Local Middleware
### Install Print Queues