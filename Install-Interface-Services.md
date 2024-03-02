## Windows Service Installation

<img width="596" alt="Command_Prompt_Adminstrator" src="https://github.com/C4J/Commander4j/assets/20553038/191acfbe-b2af-409e-8dc3-b0f1afaec191">
<br>
In order to create the service we need to run a program from the Command Prompt with Administrator permissions. From the Start menu start typing "Command" and when the Command Prompt option appears select the "Run as Administrator" option.
<br><br>
<img width="342" alt="Command_Prompt_Confirm" src="https://github.com/C4J/Commander4j/assets/20553038/606007a1-c6c9-4109-b4fa-dac050724112">
<br>
You will then need to confirm that you want to run the program with admin permissions.
<br><br>
<img width="759" alt="Service_Install" src="https://github.com/C4J/Commander4j/assets/20553038/f6870fc1-0912-4d3f-a7a3-1916189b8a21">
<br>
When the command prompt (terminal) is opened you will see a window like the one shown below.
We now need to change into the folder where we installed Commander4j. To do this we use the CD "change directory command" like this
<br><br>

<code style="color : yellow">cd \Commander4j</code>

Once you have changed into the folder we need to run the program Service4j with 2 parameters.

<code style="color : yellow">service4j /install Commander4j_Interfaces</code>

In the example above we have used a parameter called "Commander4j_Interfaces" but we could have chosen a different name as long as it did not contain any spaces. If you planning to install more than one copy of Commander4j on the server you may choose to use a different names.
<br><br>
<img width="587" alt="Services1" src="https://github.com/C4J/Commander4j/assets/20553038/f9084d1a-d7da-4d09-bab6-230331cc2b31">
<br>
We now need to make some changes to the service we have created so that it will have the necessary permission to read and write files on the local hard disk and possibly your network. Run the Services app from the Start menu.
<br><br>
<img width="577" alt="Services2" src="https://github.com/C4J/Commander4j/assets/20553038/189d4e4d-861d-4f94-9ff7-e0d9a01f207e">
<br>
In the Services app you will see the names of the services listed (typically in alphabetical order). Find the service we just created "Commander4j_Interfaces" 
<br><br>
<img width="304" alt="Services3" src="https://github.com/C4J/Commander4j/assets/20553038/052365bd-a331-48e2-8c41-aefe86e5c1ac">
<br>
By default the service we have just created is running under a local system account. If the interface service has to read and write messages to specific folders including network shares then we need to change the name of the account which the service logs on as to one that has permissions to read/write to those locations.
<br><br>
<img width="880" alt="Services4" src="https://github.com/C4J/Commander4j/assets/20553038/11ecf959-e650-425a-8951-b655236d10c8">
<br>
Lastly but very importantly we need to tell the interface service which of the host (database) connections to use. 
<br><br>

Each interface service (windows service) can only process messages for a single database, therefore, if you have more than one commander4j database then you will need to install addition copies of the software into different directories.


