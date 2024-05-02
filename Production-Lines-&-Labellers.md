These screens are used to define the production lines and associated labelling machines. When you use the Label Print screen within C4J you can either opt to send data directly to a print queue - or you can assign the order to a production line.

If you select the latter option the data required for label printing will be exported as part of the Interfaces to a folder where it can be collected by an external program. This is the mechanism used by both the [AutoLab4j](https://github.com/C4J/Commander4j-AutoLab/wiki) and [Labeller](https://github.com/C4J/Commander4j-LabelServer/wiki) applications.

<img width="1171" alt="ProductionLines" src="https://github.com/C4J/Commander4j/assets/20553038/1ba76a58-cd1b-4fa7-9e9f-57c28d63fa05">

The above screen shows the definition for the production line called "Line 1". You can see that a labeller has been assigned to it, however more that one labeller can be assigned to a single line if needed. When the operator assigns an order to the line the interface routine will create a file (CSV) for each of the labellers.


<img width="1048" alt="LabelPrinters" src="https://github.com/C4J/Commander4j/assets/20553038/4aa282f1-7d38-4a52-9bb5-323835cad785">
