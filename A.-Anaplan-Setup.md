## Step by Step Guide on Anaplan settings

### Assumptions
* This example assumes there is only one file selected for Integration. List name is `File List` with one member `File 1`.
* This example also assumes the API being called takes in a Month as an argument. The user could request for Feb 23 and that argument is passed on from NUX to EasySync which then filters the downloadedfile to only that month or passes that on as a query parameters
* Assumes a Process has already been created to first truncate previously loaded data, and then an import action to create members in the list and another import action to update the module


### Create Integration Control module

1. Create a module named as `Control Integration` dimensioned by `File List`
2. Create the following Line Items with their respective formats

![image](https://github.com/EliteEPM/EasySync/assets/146175575/01fd4e31-ba44-4c1f-bb10-6a889ef7ec7b)


**3. Formulas**

**Line Item**|**Formula**|**Explanation**
:-----:|:-----:|:-----:
Month|`<User Input>`| This is the month that the file is requested for (Optional)
Request file?|`<User Input>`| User checks this boolean from NUX to kick off the integration
File Requested?|`<EasySync Input>`| EasySync confirms that the request has been received and user receives visual confirmation
File downloaded?|`<EasySync Input>`| EasySync confirms that the file API is triggered and the file is downloaded from source system
File Uploaded and processing?|`<EasySync Input>` | EasySync confirms that it has uploaded the file into Anaplan and is running the process
Date and time|`<EasySync Input>` | Line item that EasySync updates after each successful run with the latest run time
DCA Write|NOT File Requested? AND ISNOTBLANK(Month)| Stops multiple requests from being submitted, and enforces the query parameter (in this case the Month selection) Apply as a write driver on the Request file? line item
Status|IF Request file? AND NOT File Requested? AND NOT File downloaded? AND NOT 'File Uploaded and processing?' THEN Request received by Server ELSE IF Request file? AND File Requested? AND NOT File downloaded? AND NOT 'File Uploaded and processing?' THEN Downloading File ELSE IF Request file? AND File Requested? AND File downloaded? AND NOT 'File Uploaded and processing?' THEN File Downloaded, beginning Upload ELSE IF Request file? AND File Requested? AND File downloaded? AND 'File Uploaded and processing?' THEN File Processed ELSE Awaiting request| A text message explaining to the user which stage is currently working
Progress|IF Request file? AND NOT File Requested? AND NOT File downloaded? AND NOT 'File Uploaded and processing?' THEN 0.1 ELSE IF Request file? AND File Requested? AND NOT File downloaded? AND NOT 'File Uploaded and processing?' THEN 0.35 ELSE IF Request file? AND File Requested? AND File downloaded? AND NOT 'File Uploaded and processing?' THEN 0.7 ELSE IF Request file? AND File Requested? AND File downloaded? AND 'File Uploaded and processing?' THEN 1 ELSE 0| A number explaining to the user which stage is currently working in terms of percentage. File Request is hardcoded to 35%, File downloaded to 70% and fully completed is 100%
Success %|Integration History.Success Int[SELECT: History.All] / Integration History.Int[SELECT: History.All]| Optional line items if integration long term monitoring is configured
Failure %|1 - Success %| Optional line items if integration long term monitoring is configured


**4. Create a Saved View in the Control Integration module**

We will use this view to read the data from Anaplan via transactional APIs. Name this saved view as `Integration View`

<img width="445" alt="image" src="https://github.com/EliteEPM/EasySync/assets/146175575/0d39e4bc-9679-4e25-bc9e-80dca830c97d">



### NUX Setup  


<img width="1674" alt="SCR-20231030-oqch" src="https://github.com/EliteEPM/EasySync/assets/146175575/97189180-5bd9-4623-8541-a11d8c3802c5"> 
 
Use this as a reference, or change it as per your requirement  

Anaplan setup is now complete!