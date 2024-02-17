The Waste Module is designed to allow you to record where waste is being generated in a manufacturing environment and then report on it so that you can easily determine which areas might benefit from improvement.

This module is part of Commander4j version 8.02 or newer and some example data has been included to illustrate how it can be configured. By default, the Waste module/options will be assigned to a new user group called WASTE. If you don't see these options when you logon to Commander4j you will need to be added to this group and then logon again.

# Example Factory
In order to understand the demo data, you should review the diagram below. This diagram represents a totally fictitious factory so don't worry if it does not make any kind of sense from a manufacturing perspective.
![Waste_virtual_factory](https://github.com/C4J/Commander4j/assets/20553038/61eb54ea-a0ca-4f1a-87a7-63883523a01d)

# Physical Location IDs
The first thing you should notice is that some physical waste recording points have been marked in red and yellow. These physical locations have been defined within the database and will subsequently be linked/grouped to logical reporting id's.

These physical locations are recorded in the Waste Locations screen which you can see below. When creating a new location in the database you will find that certain special characters that cannot be represented in a barcode will be automatically replaced with underscores. You can edit an existing entry by double-clicking on a row, or selecting a row and clicking on the edit button.

![Waste_location_1](https://github.com/C4J/Commander4j/assets/20553038/debac6c7-8faa-4f40-b793-30b94216406f)

When you define a location you can specify which types of waste can be recorded in this location. You may, for example, have a location (bin) which is for putting only recyclable cardboard in. You can also indicate if the operator needs to record the current Process Order and/or the Reason of why waste has been generated. The permitted types shown on this screen can be defined within the application.

![2000px-Waste_location_2](https://github.com/C4J/Commander4j/assets/20553038/24b1609b-753a-4ed0-a9ce-b80e81e8863c)


