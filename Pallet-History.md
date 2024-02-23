<img width="1010" alt="PalletHistory1" src="https://github.com/C4J/Commander4j/assets/20553038/0695c192-eb90-49e0-b187-59eed7a5f587">
<br><br>
In addition to performing the role of recording the history of a SSCC, the database also uses the Transaction Ref in the first column to drive the interfaces.
<br><br>
If you look at the transactions above for example you will see one of the rows is described as a PROD DEC CONFIRM and in the "Ref" column you will see a transaction number - 13 in this example. If we assume that the interfaces have been configured and running then when the pallet was confirmed the system would have passed this transaction number to the interface module. All the information required in the output message can be derived by the interfaces looking at this entry in Pallet History.
<br><br>
See [[Interface Admin]]

