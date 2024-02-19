The interfacing functionality is very flexible and comes in 2 main parts. The core Commander4j application and its own standard xml interface messages which you can use. However it's likely that you would probably be exporting data from another system in whatever format that provides. To help bridge the gap between two incompatible systems you should consider using a middleware application. Commander4j as a separate free open source middleware module which has a number of sample message transformations included within it. You could for example read a CSV file from your ERP solution and use middleware to convert it into an XML message for Commander4j. Likewise you could take an output message from Commander4j and convert it into a flat ascii file for your ERP system.

Click on the [[Utilities]] link for a list of associated utilities which may prove useful.


<img width="986" alt="Interface_Admin" src="https://github.com/C4J/Commander4j/assets/20553038/dc8471fa-0b76-4e9d-bd53-ab4175b93482">
<br><br>
<img width="999" alt="Interface_Log" src="https://github.com/C4J/Commander4j/assets/20553038/ccc2e218-5733-478a-b9ee-a1aa2a1031fa">

