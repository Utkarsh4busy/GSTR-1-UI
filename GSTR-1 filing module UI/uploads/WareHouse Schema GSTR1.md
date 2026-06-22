**1\. \`company\`**

* Purpose: Core company profile details.  
* Required By: GSTR1

| Column Name | Type | Required By | Description |
| :---- | :---- | :---- | :---- |
| tenant\_id | string | GSTR1 | Name of db in which company data present |
| id | int | GSTR1 | Primary key of table |
| company\_id | int | GSTR1 | Company id of integrating platform |
| source | string | GSTR1 | integrated platform name, Eg:  mazu , busy |
| name | string | GSTR1 | company name |
| gstin | string | GSTR1 | Seller GSTIN |
| gt | float | GSTR1 | Gross Turnover of the taxpayer in the previous FY |
| state\_code | string | GSTR1 | First 2 digits of GSTIN |
| is\_deleted | bool | GSTR1 | Soft delete flag indicating whether the record has been logically deleted. |
| created\_at | Datetime | GSTR1 | Timestamp when the row was created |

**2\. \`global\_hsn\`**

* Purpose: Stores HSN/SAC codes.  
* Required By: GSTR1

| Column Name | Type | Required By | Description |
| :---- | :---- | :---- | :---- |
| id | int | GSTR1 | Primary key of  table |
| hsn\_id | int | GSTR1 | Unique Identifier |
| description | string | GSTR1 | description of goods sold |
| code | int | GSTR1 | 4 to 8-digit HSN/SAC code |

**3\. \`customer\`**

* Purpose: Master table for customers/ party  
* Required By: GSTR1

| Column Name | Type | Required By | Description |
| :---- | :---- | :---- | :---- |
| id | int | GSTR1 | Primary key of table |
| customer\_id | int | GSTR1 | Unique Identifier  |
| name | string | GSTR1 | Registered trade/legal name. |
| gstin | string | GSTR1 | GSTIN of the buyer. Empty for unregistered/B2C transactions. |
| state\_code | string | GSTR1 | Party State code |
| isCountryIndia | bool | GSTR1 | Country is india or not |
| is\_deleted | bool | GSTR1 | Soft delete flag indicating whether the record has been logically deleted. |

**4\. \`sl\_inv\`**

* Purpose: Sales invoice data.  
* Required By: GSTR1

| Column Name | Type | Required By | Description |
| :---- | :---- | :---- | :---- |
| id | int | GSTR1 | Primary key of table |
| fk\_company\_id | int | GSTR1 | fk to company table |
| invoice\_id | int | GSTR1 | Unique Identifier |
| invoice\_no | string | GSTR1 | Reference / Voucher Number |
| invoice\_date | date | GSTR1 | Date of sale |
| section\_type | array of string | GSTR1 | array containing sectionsValues \[“B2B”, “NIL”,”DOC ISSUE”....\] |
| total\_invoice\_amt | float | GSTR1 | Net amount (final invoice value) including tax. |
| total\_tax\_amt | float | GSTR1 | Total invoice GST |
| pos | string | GSTR1 | Place of Supply. Matches the state code of the customer's billing address. |
| fk\_customer\_id | int | GSTR1 | fk to customer table |
| cgst\_amt | float | GSTR1 | Total Central tax |
| sgst\_amt | float | GSTR1 | Total State tax |
| igst\_amt | float | GSTR1 | Total Integrated tax |
| export\_type | ENUM (string) | GSTR1 | Supplies exported types Values- WithPay(WPAY), WithoutPay(WOPAY) |
| shipping\_bill\_no | string | GSTR1 | Export shipping bill. |
| shipping\_bill\_date | Date | GSTR1 | Export shipping bill date. |
| port\_code | string | GSTR1 | Port Code |
| invoice\_type | ENUM (string) | GSTR1 | tax payer action Values \- "R","DE","SEWP","SEWOP","CBW" Invoice type classification for B2B. 'R' \= Regular'DE' \= Deemed Export'SEWP' \= SEZ Supply With Payment'SEWOP' \= SEZ Supply Without Payment‘CBW' \= Customs Bonded Warehouse. |
| is\_reverse\_charge | bool | GSTR1 | GST is payable by the recipient instead of the supplier under the Reverse Charge Mechanism (RCM) |
| supply\_type | ENUM (string) | GSTR1 | Possible values: INTRA (within the same state) or INTER (between different states). |
| expt\_amt | float | GSTR1 | Exempted value |
| nil\_amt | float | GSTR1 | Nil rated value. |
| ngsup\_amt | float | GSTR1 | Non-GST supply value. |
| doc\_num | ENUM (string) | GSTR1 | Document serial number or document sequence number reported in the Document Issued section. Numeric document type ID as per GST portal mapping.1=Invoices for outward supply  2=Invoices for inward supply (RCM) 3=Revised invoice | 4=Debit Note 5=Credit Note 6=Receipt Voucher 7=Payment Voucher 8=Refund Voucher 9=Delivery Challan (job work) 10=Delivery Challan (semi-finished) 11=Delivery Challan (other) 12=Bill of Supply. |
| ecom\_operator\_gstin | string | GSTR1 | GSTIN of the E-commerce Operator |
| operator\_under\_sec\_52 | bool | GSTR1 | Indicates whether the E-commerce Operator is liable to collect TCS under Section 52 of the CGST Act. |
| operator\_under\_sec\_9\_5 | bool | GSTR1 | Indicates whether the E-commerce Operator is liable to pay GST under Section 9(5) of the CGST Act |
| createdAt | Datetime | GSTR1 | for sorting the invoices in doc\_issue starting from to series ( goes to creationDateTime field) |
| is\_deleted | bool | GSTR1 | Soft delete flag indicating whether the record has been logically deleted. Used for insert value in is\_cancelled field in json. |

**5\. \`sl\_inv\_item\`**

* Purpose: Line items of sales invoices.  
* Required By: GSTR1

| Column Name | Type | Required By | Description |
| :---- | :---- | :---- | :---- |
| id | int | GSTR1 | Primary key of table |
| invoice\_item\_id | int | GSTR1 | Unique Identifier |
| fk\_invoice\_id | int | GSTR1 | fk to sl\_inv table |
| qty | float | GSTR1 | quantity of items |
| fk\_hsn\_id | int | GSTR1 | fk to global\_hsn table |
| unit\_selected | string | GSTR1 | unit type like "Pcs" |
| tax\_percent | float | GSTR1 | GST rate applicable to the item. |
| taxable\_amt | float | GSTR1 | Taxable value of the item |
| igst\_amt | float | GSTR1 | Integrated tax |
| cgst\_amt | float | GSTR1 | Central tax |
| sgst\_amt | float | GSTR1 | State tax |
| cess\_amt | float | GSTR1 | Cess tax |
| state\_cess\_amt | float | GSTR1 | State-specific cess amount levied by certain states, |
| created\_at | Datetime | GSTR1 | Timestamp indicating when the record was created |

**6\.  \`credit\_note\`**

* Purpose: Adjustments issued to parties.  
* Required By: GSTR1

| Column Name | Type | Required By | Description |
| :---- | :---- | :---- | :---- |
| id | int | GSTR1 | Primary key of table |
| note\_id | int | GSTR1 | Unique Identifier |
| note\_no | string | GSTR1 | Reference / Voucher Number |
| note\_date | Date | GSTR1 | Date of sale |
| section\_type | array of string | GSTR1 | array containing sections like \["CNDR", "CDNUR" \] |
| invoice\_type | ENUM(string) | GSTR1 | tax payer actionValues for CDNUR section: "B2CL", "EXPWP", "EXPWOP" Values for CDNR section: "R", "DE", "SEWP","SEWOP", "CBW" Description: 'B2CL' \= Unregistered large consumer'EXPWP' \= Export with payment'EXPWOP' \= Export without payment.                      'R' \= Regular'DE' \= Deemed Export'SEWP' \= SEZ Supply With Payment'SEWOP' \= SEZ Supply Without Payment‘CBW' \= Customs Bonded Warehouse. |
| total\_note\_amt | float | GSTR1 | Net amount including tax. |
| fk\_company\_id | int | GSTR1 | fk to company table |
| fk\_customer\_id | int | GSTR1 | fk to customer table |
| total\_taxable\_amt | float | GSTR1 | Total voucher GST |
| pos | string | GSTR1 | Place of Supply |
| cgst\_amt | float | GSTR1 | Total Central tax |
| sgst\_amt | float | GSTR1 | Total State tax |
| igst\_amt | float | GSTR1 | Total Integrated tax |
| note\_type | string | GSTR1 | voucher type Value “C” |
| original\_vch\_no | string | GSTR1 | original invoice no whose value or tax is being adjusted. |
| created\_at | dateTime | GSTR1 | Timestamp indicating when the record was created |
| is\_deleted | bool | GSTR1 | Soft delete flag indicating whether the record has been logically deleted. Used for insert value in is\_cancelled field in json. |

**7\.  \`credit\_note\_item\`**

* Purpose: Line items of credit invoices .   
* Required By: GSTR1

| Column Name | Type | Required By | Description |
| :---- | :---- | :---- | :---- |
| id | int | GSTR1 | Primary key of table |
| credit\_note\_item\_id | int | GSTR1 | Unique Identifier |
| fk\_credit\_note\_id | int | GSTR1 | fk to credit\_note table |
| qty | float | GSTR1 | quantity of items |
| fk\_hsn\_id | int | GSTR1 | fk to global\_hsn table |
| unit\_selected | string | GSTR1 | unit type like "Pcs" |
| tax\_percent | float | GSTR1 | GST rate applicable to the item. |
| taxable\_amt | float | GSTR1 | Taxable value of the item |
| igst\_amt | float | GSTR1 | Integrated tax |
| cgst\_amt | float | GSTR1 | Central tax |
| sgst\_amt | float | GSTR1 | State tax |
| cess\_amt | float | GSTR1 | Cess tax |
| state\_cess\_amt | float | GSTR1 | State-specific cess amount levied by certain states, |
| created\_at | Datetime | GSTR1 | Timestamp indicating when the record was created |

**8.\`debit\_note\`**

* Purpose:  Adjustments issued to parties.    
* Required By: GSTR1

| Column Name | Type | Required By | Description |
| :---- | :---- | :---- | :---- |
| id | int | GSTR1 | Primary key of table |
| note\_id | int | GSTR1 | Unique Identifier |
| note\_no | string | GSTR1 | Reference / Voucher Number |
| note\_date | Date | GSTR1 | Date of sale |
| section\_type | array of string | GSTR1 | array containing sections like \["CNDR", "CDNUR" \] |
| invoice\_type | ENUM(string) | GSTR1 | tax payer actionValues for CDNUR section: "B2CL", "EXPWP", "EXPWOP" Values for CDNR section: "R", "DE", "SEWP","SEWOP", "CBW" Description: 'B2CL' \= Unregistered large consumer'EXPWP' \= Export with payment'EXPWOP' \= Export without payment.                      'R' \= Regular'DE' \= Deemed Export'SEWP' \= SEZ Supply With Payment'SEWOP' \= SEZ Supply Without Payment‘CBW' \= Customs Bonded Warehouse. |
| total\_note\_amt | float | GSTR1 | Net amount including tax. |
| fk\_company\_id | int | GSTR1 | fk to company table |
| fk\_customer\_id | int | GSTR1 | fk to customer table |
| total\_taxable\_amt | float | GSTR1 | Total voucher GST |
| pos | string | GSTR1 | Place of Supply |
| cgst\_amt | float | GSTR1 | Total Central tax |
| sgst\_amt | float | GSTR1 | Total State tax |
| igst\_amt | float | GSTR1 | Total Integrated tax |
| note\_type | string | GSTR1 | voucher type Value “D” |
| original\_vch\_no | string | GSTR1 | original invoice no whose value or tax is being adjusted. |
| created\_at | dateTime | GSTR1 | Data ingestion timestamp |
| is\_deleted | bool | GSTR1 | delete flag |

**9.\`debit\_note\_item\`**

* Purpose:   Line items of debit invoices.  
* Required By: GSTR1

| Column Name | Type | Required By | Description |
| :---- | :---- | :---- | :---- |
| id | int | GSTR1 | Primary key of table |
| debit\_note\_item\_id | int | GSTR1 | Unique Identifier |
| fk\_debit\_note\_id | int | GSTR1 | fk to debit\_note table |
| qty | float | GSTR1 | quantity of items |
| fk\_hsn\_id | int | GSTR1 | fk to global\_hsn table |
| unit\_selected | string | GSTR1 | unit type like "Pcs" |
| tax\_percent | float | GSTR1 | GST rate applicable to the item. |
| taxable\_amt | float | GSTR1 | Taxable value of the item |
| igst\_amt | float | GSTR1 | Integrated tax |
| cgst\_amt | float | GSTR1 | Central tax |
| sgst\_amt | float | GSTR1 | State tax |
| cess\_amt | float | GSTR1 | Cess tax |
| state\_cess\_amt | float | GSTR1 | State-specific cess amount levied by certain states, |
| created\_at | Datetime | GSTR1 | Timestamp indicating when the record was created |

**10\. \`receipt\`**

* Purpose: Tracks customer vendor receipts.  
* Required By: GSTR1

| Column Name | Type | Required By | Description |
| :---- | :---- | :---- | :---- |
| id | int | GSTR1 | PK |
| receipt\_id | int | GSTR1 | Source voucher id |
| fk\_company\_id | int | GSTR1 | FK Company |
| receipt\_no | string | GSTR1 | Receipt Voucher Number |
| receipt\_date | date | GSTR1 | Receipt date |
| section\_type | array of string | GSTR1 | array containing sections.Value \[“AT”\] only |
| fk\_customer\_id | int | GSTR1 | Customer |
| total\_amount | float | GSTR1 | Total voucher value |
| total\_taxable\_value | float | GSTR1 | Total taxable advance |
| pos | string | GSTR1 | Place of Supply |
| supply\_type | ENUM (string) | GSTR1 | Possible values: INTRA (within the same state) or INTER (between different states). |
| cgst\_amt | float | GSTR1 | Total CGST |
| sgst\_amt | float | GSTR1 | Total SGST |
| igst\_amt | float | GSTR1 | Total IGST |
| cess\_amt | float | GSTR1 | Total Cess |
| is\_deleted | bool | GSTR1 | Soft delete |
| created\_at | datetime | GSTR1 | Ingestion timestamp |

**11\. \`receipt\_item\`**

* Purpose: Line items of receipts.  
* Required By: GSTR1

| Column Name | Type | Required By | Description |
| :---- | :---- | :---- | :---- |
| id | int | GSTR1 | Primary key of table |
| receipt\_item\_id | int | GSTR1 | Unique Identifier |
| fk\_receipt\_id | int | GSTR1 | fk to receipt table |
| fk\_hsn\_id | int | GSTR1 | fk to global\_hsn  table |
| qty | float | GSTR1 | quantity of items |
| unit\_selected | string | GSTR1 | unit type like "Pcs” |
| tax\_percent | float | float | GST rate applicable to the item. |
| taxable\_amt | float | GSTR1 | Taxable value of the item |
| igst\_amt | float | GSTR1 | Integrated tax |
| cgst\_amt | float | GSTR1 | Central tax |
| sgst\_amt | float | GSTR1 | State tax |
| cess\_amt | float | GSTR1 | Cess tax |
| state\_cess\_amt | float | GSTR1 | State-specific cess amount levied by certain states |
| created\_at | datetime | GSTR1 | Timestamp indicating when the record was created |

