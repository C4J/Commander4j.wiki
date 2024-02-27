See also [[Production Declaration]] and [[Production Confirmation]]

<img width="792" alt="Pallet label2" src="https://github.com/C4J/Commander4j/assets/20553038/7c4ec5fc-ec8e-42fb-b033-ee6fc32de8d1">
<br><br>
The above screen is used to print Pallet Labels (labels which include a unique Serial Shipping Container Code - SSCC). The number sequence used is define in the [[System Keys]] screen.
<br><br>
There are two methods to print a label depending on the type or printer/labeller that you want to use and this is described in the [[Pallet Label Printing]] page.
<br><br>

| Field | Description |
| :-: | :- |
| 1 | Process Order or Works Order Number can be typed in or picked using the lookup button. |
| 2 | Process Order Status is shown in $\color{red}{\textsf{RED}}$ if the order is closed. |
| 3 | Date of Manufacture will default to the computers system clock but you can amend it manually if necessary. The expiry date of the pallet is calculated by adding the shelf life to the date of manufacture. |
| 4 | The screen determines what a full pallet quantity would contain by reference to [[Material UOMs]] |
| 5 | Expiry Date is calculated by adding the Shelf Life settings found in the [[Materials]] screen to the Date of Manufacture but you can override if necessary. |
| 6 | Preview is only applicable for "Standard" reports which are created for any printer. If you change the PALLET_LABEL module to use a Zebra ZPL compatible Label then you won't be able to preview the label on screen. |
| 7 | Number of SSCC's is not necessarily the same as number of labels. Some reports will print labels in pairs so 1 SSCC = 2 labels which have the same SSCC. This is common place as placing a pallet label on 2 difference faces of a pallet makes it more likely that at least one will be visible at all times. |
| 8 | The Label button is used to generate a label and sent it do the printer from the desktop client and is subtly different to the Assign to Labeller button (10) which is used to drive external labelling applications such as the [AutoLab](https://github.com/C4J/Commander4j-AutoLab/releases) application. |
| 9 | This is the name of the print queue that you want the label to be sent to when using the Label button (8). It is important to understand the difference between the type types of label printing mechanisms and the print queue requirements. See [[Printer Queues]] |
| 10 | See [[Process Order Assign to Labeller]] |
| 11 | The [[Confirmed Status]] checkbox is important as it triggers the generation of an outbound Production Declaration message. You have 2 options here. If you want to print all your labels in advance you can leave the confirmed checkbox unselected - you can then confirm each pallet using the Production Confirmation transaction on the desktop or scanner. If you want you can confirm as you print. The deciding factory comes back to traceability. If you want the date of manufacture to be accurate you should not confirm the pallet label when it is printed but do it when the pallet is actually ready to have the label applied. |
| 12 | The structure - content of the [[Batch Number]] gets its default format from the [[System Keys]] screen. However you can override it on the [[Customers]] screen. This allows the content of the label to be different depending on which customer id is assigned to the [[Process Orders]] |

<br>
<img width="799" alt="Pallet_Label_Preview2" src="https://github.com/C4J/Commander4j/assets/20553038/c3b9de96-8e09-4946-9288-bdad9ce7ffe0">
<br>
An example of a pallet label printed on a Zebra XiIII Plus (300dpi)
<br>


![Zebra_Printed_Label](https://github.com/C4J/Commander4j/assets/20553038/d41085c2-167b-425a-b2d8-8b0014e2c049)
<br><br>
Labels designed for barcode printers rather than general reports are defined within the Labels folder. For example label definitions look at the [[Label Design Template]] page.
<br><br>

```
DEFINE BARCODE BARCODE1   02<PADLEFT(<*EAN*>,14,0)>20<PADLEFT(<*VARIANT*>,2,0)>15<EXPIRYDATE(yy)><EXPIRYDATE(MM)><EXPIRYDATE(dd)>37<*QUANTITY^0000*>^10<*BATCH_NUMBER*>
DEFINE BARCODE BARCODE2   00<*SSCC*>
DEFINE BARCODE FNC1       >8
DEFINE BARCODE CODEA      >9
DEFINE BARCODE CODEB      >6
DEFINE BARCODE CODEC      >;
DEFINE BARCODE END        *END*

/* Label initialisation  /*

^XA^LT0060^XZ^XA
^PW1800
/* =====================================LABEL 1=========================================================================== */

/* Heading for Label 1 */

^FO60,0002^A0N,120,110^CI27^FH^FD<*CUSTOMER_NAME*>^FS

^FO1625,0002^A0N,120,110^CI27^FDL<*LABEL_NO*>^FS

/* CS3 and SAP Product Codes */

^FO80,0190^A0N,50,50^CI27^FDMATERIAL^FS

^FO80,0250^A0N,100,100^CI27^FD<*MATERIAL*>^FS

/* MAFF Statement */

^FO0080,0370^A0N,50,50^CI27^FH^FD<*HEADER_COMMENT*>^FS

/* Printed by xxxxxxxxxxxxxxxx * /

^FO1400,0400^A0N,30,30^CI27^FDCommander4j <VERSION()>^FS

/* Horizontal Bar and Sight Lines */

^FO25,0420^GB0,80,9^FS
^FO1770,0420^GB0,80,9^FS
^FO55,0450^GB1690,0,6^FS

/* Pallet Number SSCC */

^FO80,0490^A0N,50,50^CI27^FDSSCC^FS
^FO080,0550^A0N,240,160^CI27^FD<SUBSTRING(<*SSCC*>,1,3)>^FS
^FO390,0550^A0N,240,160^CI27^FD<SUBSTRING(<*SSCC*>,4,5)>^FS
^FO850,0550^A0N,240,160^CI27^FD<SUBSTRING(<*SSCC*>,9,5)>^FS
^FO1300,0550^A0N,240,160^CI27^FD<SUBSTRING(<*SSCC*>,14,5)>^FS

/* Horizontal Bar and Sight Lines */

^FO25,0760^GB0,80,9^FS
^FO1770,0760^GB0,80,9^FS
^FO55,0790^GB1690,0,6^FS

/* Content EAN Variant Quantity & Layers*/

^FO80,0830^A0N,50,50^CI27^FDCONTENT^FS
^FO830,0830^A0N,50,50^CI27^FDVARIANT^FS
^FO1100,0830^A0N,50,50^CI27^FDCOUNT^FS
^FO1450,0830^A0N,50,50^CI27^FDLAYERS^FS

^FO80,0890^A0N,100,100^CI27^FD<PADLEFT(<*EAN*>,14,0)>^FS

/* ^FO830,0890^A0N,100,100^CI27^FD/^FS
^FO830,0890^A0N,100,100^CI27^FD<PADLEFT(<*VARIANT*>,2,0)>^FS
^FO1100,0890^A0N,100,100^CI27^FD<*QUANTITY*>^FS
^FO1450,0890^A0N,100,100^CI27^FD<*LAYERS*>^FS

/* Product Description */

^FO80,1070^A0N,50,50^CI27^FDDESCRIPTION^FS
^FO080,1130^A0N,100,75^CI27^FH^FD<*DESCRIPTION*>^FS

/* Horizontal Bar and Sight Lines */

^FO25,1220^GB0,80,9^FS
^FO1770,1220^GB0,80,9^FS
^FO55,1250^GB1690,0,6^FS

/* Batch (Works Order) and Best Before End Date */

^FO200,1300^A0N,50,50^CI27^FDBATCH/LOT^FS

^FO900,1300^A0N,50,50^CI27^FDBEST BEFORE (MM YYYY)^FS

^FO200,1360^A0N,100,100^CI27^FD<*BATCH_NUMBER*>^FS
^FO1085,1360^A0N,100,100^CI27^FD<EXPIRYDATE(MM)> <EXPIRYDATE(yyyy)>^FS

/* Horizontal Bar and Sight Lines */

^FO25,1450^GB0,80,9^FS
^FO1770,1450^GB0,80,9^FS
^FO55,1480^GB1690,0,6^FS

/* Top Barcode */

^BY5,3.0^FO100,1533^BCN,350,N,N,Y,N^FR^FD<*BARCODE1*>^FS
^FO150,1886^A0N,56,52^CI27^FR^FD(02)<PADLEFT(<*EAN*>,14,0)>(20)<PADLEFT(<*VARIANT*>,2,0)>(15)<EXPIRYDATE(yy)><EXPIRYDATE(MM)><EXPIRYDATE(dd)>(37)<*QUANTITY*>(10)<*BATCH_NUMBER*>^FS

/* Bottom Barcode */

^BY9,3.0^FO175,1990^BCN,380,N,N,Y,N^FR^FD<*BARCODE2*>^FS
^FO600,2373^A0N,56,52^CI27^FR^FD(00)<*SSCC*>^FS

/* Horizontal Bar and Sight Lines */

^FO25,2420^GB0,80,9^FS
^FO1770,2420^GB0,80,9^FS
^FO55,2450^GB1690,0,6^FS


^XZ

/* End of Label */


^XA^LT0060^XZ^XA

/* End of Label */
```
