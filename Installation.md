== Install Database ==

Commander can work with [[mySQL]], [[MSSQL]] or [[Oracle]] databases. Without going into the specifics of how each database product works the following is a checklist of what needs to be done in order to prepare the database for use with Commander4j.<br>

=== [[mySQL]] ===
 A detailed guide showing how to install mySQL under windows can be found [[mySQL|here]].<br>
* Create a database/schema user account for Commander4j to use.<br> 
* Create a user which has the newly created database as it's default schema.<br> 
* Ensure that the new user has sufficient permissions to create tables/indexes/views etc.<br>
* Better to grant too much rather than too little initially.<br>
* Ensure that the database is using TCP/IP (SQL Server).<br>
* Ensure that the database is accepting remote connections (All)<br>
* Ensure that the user is allowed to connect remotely (mySQL)<br>
<br>
mySQL installation guide can be found here. [http://downloads.mysql.com/docs/mysql-installation-excerpt-5.6-en.a4.pdf]

=== [[SSQL|Microsoft SQL Server]] ===
 A detailed guide showing how to install MS SQL under windows can be found here [https://technet.microsoft.com/en-us/library/ms143722(v=sql.90).aspx]<br>
* Create a database/schema user account for Commander4j to use.<br> 
* Create a user which has the newly created database as it's default schema.<br> 
* Ensure that the new user has sufficient permissions to create tables/indexes/views etc.<br>
* Better to grant too much rather than too little initially.<br>
* Ensure that the database is using TCP/IP (SQL Server).<br>
* Ensure that the database is accepting remote connections (All)<br>
* Ensure that the user is allowed to connect remotely (mySQL)<br>
=== [[Oracle]] ===
 A detailed guide showing how to install Oracle under windows can be found [[Oracle|here]].<br>
* Create a database/schema user account for Commander4j to use.<br> 
* Create a user which has the newly created database as it's default schema.<br> 
* Ensure that the new user has sufficient permissions to create tables/indexes/views etc.<br>
* Better to grant too much rather than too little initially.<br>
* Ensure that the database is using TCP/IP (SQL Server).<br>
* Ensure that the database is accepting remote connections (All)<br>
* Ensure that the user is allowed to connect remotely (mySQL)<br>
== Install Java ==
* Install Java 17<br>
  Recommend installing the JDK. <br>

== Install Tomcat 10.x==
* Download from [http://tomcat.apache.org/ Apache Tomcat Site]<br>
   Ensure you download the 32/64Bit Windows Service Installer package.<br>
   After installation perform the following change to the standard setup.
[[File:Tomcat Config 1.jpg]]

== Install Commander4j==
* Obtain the required installation package. 
   This can be downloaded from [http://www.commander4j.com Commander4j Website]<br>
   On a server select the "Full" install option from the setup screen - normally a users PC will require the "Workstation" install.<br>

== Configure Commander4j==
* Setup Hosts (Database Connections)
  When commander is initially installed you will find a number of dummy database connections are already defined. You may find it easier to amend <br>
  one of these rather than create a new connection. To manage the database connections you should run [[Setup4j]] from the Commander4j program shortcuts. <br>

* [[Configuration|Database Configuration]]

The 1st step is to install and/or identify the database software that you plan to use with Commander4j. As mentioned previously this can be mySQL, Microsoft SQL Server (including SQL Express) or Oracle (including XE).

== Configure Tomcat / Web Application ==
 Installing the web element of Commander4j is very simple and requires you to copy 2 files from the Commander4j install directory into the Tomcat directory as follows.<br>
 Stop the Apache Tomcat service if it is running.<br>
 If you are upgrading from a previous version of Commander delete the following directory. "F:\Apps\Apache\Tomcat\WebApps\'''b6web'''"<br> 
 Copy the file  'b4web.war which will be found in the Commander4j directory into  WebApps subdirectory of the Tomcat installation directory.<br >
 Start the Apache Tomcat Service.<br> 
 You should then notice that the b6web directory has been created under WebApps.<br>
 Now update the list of hosts that the web application can connect to by :-<br>
 Copy (overwrite) the existing hosts file by copying  "Commander4j\xml\hosts\hosts.xml" into "Tomcat 8\WebApps\b4web\xml\hosts"<br>
 You can now confirm that this is working by opening the url http://servername:8080/b4web/<br>

== Create Commander4j Services==
   See [[Commander4j Interface Services Install]]
== Install Local Middleware==
== Install Print Queues==