## Step by Step Guide on VM configurations

### VM Setup steps

1. VM configured with root access, this guide will use an Ubuntu VM
1. SSH into the VM using the root user via an IDE of your choice
1. [Optional] Set up a Python venv
1. Create a folder to host the code then
```bash
cd folder_name
git clone "https://github.com/EliteEPM/EasySync"
```
5. Open the terminal and run the following
```bash
$ pip install -r requirements.txt
```
6. Test that the Anaplan library is working correctly. There should be no errors
```bash
$ python
>>> from anaplan import AnaplanAuth
>>>
```

***

### First time credentials setup
We are using the dot-env library to create a local .env named `creds.env`. This saves the hassle of accessing/modifying OS level environment variables as well as persistence. We mainly use load and set functionalities from this library. [Click to go to dot-env repo](https://github.com/motdotla/dotenv)

The code includes a script named as `runthisfirst.py` to assist in setting up the credentials. These credentials are then used to login to Anaplan. Use the included script or set up a `creds.env` yourself
```bash
$ python runthisfirst.py
> Choose an authentication method:
> 1. Basic Authentication
> 2. Certificate Authentication
> 3. OAuth Device Code Authentication
> Enter your choice (1/2/3): 
```
Enter the desired authentication method. We enter 1 here for basic authentication
```bash
> Enter your choice (1/2/3): 1
> Enter your username: username@company.com
> Enter your password: Password123
> Basic authentication with username 'username@company.com' and password 'Password123'
> Is this information correct? (yes/no): 
```
Input yes if the details are correct. Entering no will take you back to the selected dialog box
```bash
> Basic authentication with username 'username@company.com' and password 'Password123'
> Is this information correct? (yes/no): yes
> Attempting authentication...
> Successfully validated with Anaplan
> Credentials saved in local file!
```
This means the credentials input are valid and we are able to generate the token for Anaplan login. Setup additional methods if required. If credentials expire, this script can be run again to update the environment.  
The VM setup is now complete!

### Next steps
Refer the `run.py` file and make edits to the file to suit your requirement. Alternatively create your own script using the functions in the `anaplan` library