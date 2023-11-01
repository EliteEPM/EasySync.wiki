### Detailed Explanation of the Python code in `run.py`

If you are not too familiar with Python code, this section should help you out! After reading this, you should be more comfortable making edits to the script and achieve the functionality you need. [Click to go to the script](https://github.com/EliteEPM/EasySync/blob/main/run.py)

#### Imports


We use the `sleep` module to sleep the script and create an artificial pause. `datetime` is used to refresh token as well as to get the integration run time. `os` is required to manipulate files. `pandas` is an optional import, it is used here to slice files and upload only the requested rows. `dotenv` loads the environment file containing credentials to login. `anaplan` is a custom library included in this repo to easily run common Anaplan actions

```python
from time import sleep
from datetime import datetime
import os
import pandas as pd
from dotenv import load_dotenv
from anaplan import AnaplanAuth, AnaplanModel
```

#### Login object

Usage of the `anaplan` library requires creating a login object. This object is a class encapsulating the token object and useful functions to refresh the token and look at its expiry time. Commenting code means Python ignores the section within the comment. So depending on which type of authentication you want to use, remove the #. Below we have uncommented basic authentication only. Commented sections appear in grey

```python
ENV = 'creds.env'
load_dotenv(ENV)

# Uncomment the type of login you want to use
# Basic authentication
un = os.environ.get('un')
pw = os.environ.get('pw')

login = AnaplanAuth('basic', f'{un}:{pw}')

# Certificate authentication
# pub_cert = os.environ.get('pub_cert')
# priv_key = os.environ.get('priv_key')

# login = AnaplanAuth('certificate', pub_cert, priv_key)

# OAuth Device authentication
# login = AnaplanAuth('oauth_refresh', env_filename)
```

#### Connection object

Create a connection to Anaplan by inputting the `ws_id` and `model_id` variables within the quotes. Note that it uses the `login` object created previously. We use the expiry time later. A folder for logging errors is created if it does not exist already.

```python
ws_id = ''
model_id = ''
conn = AnaplanModel(login, ws_id, model_id)
conn_expire_time = conn.expires_at

if not os.path.exists('log'):
    os.mkdir('log')
```

#### Module level settings

The comments below explain each line item and how to link it. Use [this](https://github.com/EliteEPM/EasySync/tree/main#get-all-model-specific-ids) to get module, action and file IDs to be populated here
```python
# File 1 set parameters
int_module_id = ''  # integration module name where user has access. Link to `Control Integration` module
file_view_id = '' # saved view in integration module with request parameters. Link to `Integration View` module
file_user_init = ''  # line item where user begins pull. Link to `Request file?` line item
file_sys_init_1 = ''  # Bool to mark integration process has begun. Link to `File Requested?` line item
file_sys_init_2 = ''  # Bool to mark download from source has begun. Link to `File downloaded?` line item
file_sys_init_3 = '' # Bool to mark file uploaded into Anaplan and processing. Link to `File Uploaded and processing?` line item
file_sys_time = ''  # Text on Anaplan to update latest run time. Link to `Date and time` line item
file_upload_file = ''  # ID of file to be uploaded. Link to the upload file starting with 113
file_upload_proc = ''  # Process to load the file. Link to the process which loads the file into staging module

files_dim_name = 'File List'  # Name of the dimension carrying integration files
file_name = 'File 1'  # Name of the file itself

dimension = [{"dimensionName": files_dim_name, "itemName": file_name}]
```

#### While loop
The rest of the code repeats indefinitely and performs the following steps. As soon as the loop begins, first the token expiry time is compared to current time and refreshed if necessary. Next it reads data from `Integration View` saved view via transactional APIs. Then parses the response and looks for a 'true' value if user has clicked on the request boolean and filled in the month. If a request is received, it makes the `File Requested?` boolean into True so user gets feedback on the NUX. Then it triggers source system APIs (not included in the script) and slices out data to include only the requested month data. All the while it updated booleans on Anaplan side to give user constant feedback.

After uploading the file and triggering the provided process, it first uses the monitor function to save error logs into the log folder then it uses transactional APIs to flip off the booleans it earlier marked true and also updates the `Date and time` line item to inform the last run time.

There are comments inline with the code to explain specifically step by step what occurs

```python
# begin neverending loop
while True:

    # Refresh token if time's up
    if datetime.now() > conn_expire_time:
        conn.get_token()
        conn_expire_time = conn.expires_at

    user_req = conn.read_view(file_view_id)
    user_init = user_req['rows'][0]['cells'][0]
    req_month = user_req['rows'][0]['cells'][1]

    if user_init == 'true':

        # Inform Anaplan that request is being processed by flipping a boolean
        # the data that is passed in must be a list of lists with line item name
        # dimension dict and value to be changed to
        data = [[file_sys_init_1, dimension, True]]
        # Write to Anaplan
        conn.write_cells(int_module_id, data)

        # Following code should be customized to trigger any Rest API to download from source system
        # Here we are creating a temporary file specifically to be uploaded after
		# limiting the data to a specific month then we delete the temporary file

        full_file = pd.read_csv('core_file.csv')
        sleep(10)  # Demo purpose only, delete this line in production

        data = [[file_sys_init_2, dimension, True]]
        conn.write_cells(int_module_id, data)

        filtered = full_file.query(f"Month == '{req_month}'")
        filtered.to_csv('download.csv', encoding='utf-8')
        sleep(12)  # Demo purpose only, delete this line in production

        data = [[file_sys_init_3, dimension, True]]
        conn.write_cells(int_module_id, data)

        conn.upload(file_upload_file, 'download.csv')
        conn.run(file_upload_proc)
        upload_time = str(datetime.now().replace(second=0, microsecond=0))

        # Code for failure/success logging goes here
        status = ''
        while status != 'COMPLETE':
            status = conn.status(file_upload_proc)
            sleep(2)

        with open(f'log/{upload_time} - {file_upload_proc} results.json', 'w') as f:
            f.write(str(conn.monitor(file_upload_proc)))

        # Code for upload to S3 bucket for long term tracking goes here
        # Code for history logging upload file creation and upload to Anaplan goes here

        # Inform Anaplan that integration is done and ready for the next run

        data = [
            [file_sys_init_1, dimension, False],
            [file_user_init, dimension, False],
            [file_sys_init_2, dimension, False],
            [file_sys_init_3, dimension, False],
            [file_sys_time, dimension, upload_time],
        ]

        conn.write_cells(int_module_id, data)

        os.remove('download.csv')
        # Print to console for logging
        print(f'Uploaded {file_name} at {upload_time} for month {req_month}')

    sleep(5)
```

Use this section along with the [usage](https://github.com/EliteEPM/EasySync/tree/main#usage) section to modify the code as necessary
