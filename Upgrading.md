Upgrading Commander4j is very simple. You can choose to uninstall the old version, or simply install the new version over the top of the existing version if you want. You database/host configuration is retained in both cases. Once you have updated the software you will need to re-run the Commander4j - Setup4j utility and tell it to configure each of the databases you have created. The Setup4j utility compares the structure of your current database against the requirements of the new version and applies any changes that are needed. The Commander4j database records the current database and program versions and will warn you if you attempt to run the application against an incompatible database.<br><br>I would recommend that you always take a backup of your database before upgrading, or you can run two databases, one for testing and one for live (Production). If you want to potentially run two different versions of Commander on the same computer then you will need to install them into different directories. Also be aware that the installer as shown in the image below does not tell you which path is being updated, so in this instance you maybe wiser to select "No" and then manually choose which directory to install Commander4j into.<br><br>

<img width="500" alt="Commander4j upgrade 1" src="https://github.com/C4J/Commander4j/assets/20553038/43a0ad14-1e5e-4ec5-a7bf-563f6cec2a97">

As shown above Commander4j setup will offer to upgrade your installation for you. If you have more than one instance of Commander4j installed (in separate directories) then I recommend you select the option "No" above and manually select the required path.<br><br>

<img width="500" alt="Commander4j upgrade 2" src="https://github.com/C4J/Commander4j/assets/20553038/7e279e32-47ef-455d-a5d1-0ac95c2d81e7">

Once the correct install path has been selected click on the button Next to begin the installation.<br><br>

<img width="500" alt="Commander4j upgrade 3" src="https://github.com/C4J/Commander4j/assets/20553038/8b942ef0-0d21-4c32-80f7-58c23601ada6">

The progress of the installation will be displayed on screen.<br><br>

<img width="500" alt="Commander4j upgrade 4" src="https://github.com/C4J/Commander4j/assets/20553038/10f9cbdf-e24d-40bf-9194-bafe9fe37b92">

Once the install has completed you should run the Setup4j Utility as shown here and select the database that you want to update.<br><br>

The setup program will look at your current database and check the version of the application schema you are currently running. If the current application needs to make some changes you will be notified as shown above. Note that a version number of -1 indicates that no existing database schema has been found and Setup4j will perform a clean install.<br><br>

<img width="1187" alt="Commander4j upgrade 5" src="https://github.com/C4J/Commander4j/assets/20553038/363e5378-0afe-4d9b-97f3-db474086d81d"><br><br>
Select your database from the list of hosts on the left panel and click the "Connect" button.

The program will then indicate if the database needs to be upgraded.

<img width="605" alt="Commander4j upgrade 6b" src="https://github.com/C4J/Commander4j/assets/20553038/3c764538-bbf9-46aa-8730-cd4306755695">

Click on the "AUTO Update DB" button to upgrade the database.

<img width="570" alt="Commander4j upgrade 7" src="https://github.com/C4J/Commander4j/assets/20553038/2a3dd060-a611-4beb-98d2-d242ba3343b7">

Once the update is complete the setup program will update you schema version number to the current version.<br><br>

In addition to recording the database version the setup routine will also record the current program version which should be used with the application. If a user subsequently tries to connect to the database using an earlier version of the application they will be presented with a warning message as shown below.<br><br>

<img width="413" alt="Commander4j upgrade 9" src="https://github.com/C4J/Commander4j/assets/20553038/90160ed1-797d-4d82-9c1c-3bb5be81461f"><br><br>

<img width="474" alt="Commander4j upgrade 8" src="https://github.com/C4J/Commander4j/assets/20553038/557cbed5-1091-4488-a5c5-63f2014e8fa9">

