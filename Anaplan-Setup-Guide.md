## Step by Step Guide on Anaplan settings

### Assumptions
* This example assumes there is only one file selected for Integration. List name is `File List` with one member `File 1`.
* This example also assumes the API being called takes in a Month as an argument. The user could request for Feb 23 and that argument is passed on from NUX to EasySync which then filters the downloadedfile to only that month or passes that on as a query parameters
* Assumes a Process has already been created to first truncate previously loaded data, and then an import action to create members in the list and another import action to update the module


### Create Integration Control module

1. Create a module named as `Control Integration` dimensioned by `File List`
2. Create the following Line Items with their respective formats

![image](https://github.com/EliteEPM/EasySync/assets/146175575/01fd4e31-ba44-4c1f-bb10-6a889ef7ec7b)

Explanation of line items

* Month: This is the month that the file is requested for (Optional)
* Request File?: User checks this boolean from NUX to kick off the integration
* File Requested?: EasySync confirms that the request has been received and user receives visual confirmation
* File Downloaded?: EasySync confirms that the file API is triggered and the file is downloaded from source system
* File Uploaded and Processing?: EasySync confirms that it has uploaded the file into Anaplan and is running the process
* Date and Time: Line item that EasySync updates after each successful run with the latest run time
* DCA Write: Stops multiple requests from being submitted, and enforces the query parameter (in this case the Month selection)
* Status: A text message explaining to the user which stage is currently working
* Progress: A number explaining to the user which stage is currently working in terms of percentage. File Request is hardcoded to 35%, File downloaded to 70% and fully completed is 100%
* Success % and Failure %: Optional line items if integration long term monitoring is configured


