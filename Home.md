<p align="center">
	<img width="350px" src="https://github.com/EliteEPM/EasySync/blob/main/repo_images/Easy%20Sync%20Logo.png">
</p>

# Welcome to the EasySync wiki!

## Why Use EasySync

Anaplan provides Anaplan Connect an OOTB solution which is typically used in most projects by model builders to upload files into Anaplan. There are several issues with Anaplan Connect:
* It is tough to setup
* It must be scheduled and cannot run integrations on demand
* It does not use the latest Transactional APIs
* Error logs are stored only on server and are difficult to setup and access
* Source System APIs are not supported. For instance, Anaplan Connect cannot call NetSuite APIs to query and download data

EasySync is a Free and Open Source software (under the MIT License) by Elite EPM to assist with these issues. With a little bit of Python knowledge and a VPS you can setup file integrations into Anaplan which are controlled directly on an NUX page

### Advantages
* Securely stores credentials on local machine
* Uses Anaplan transactional APIs to instantly trigger integrations
* As the project is in Python, with some API knowledge of the source system, any data can be integrated
* Clone this repository and use git for version control
* Error logs are correctly captured by default and can be uploaded to an S3 bucket. With the help of transactional APIs all the error logs links are updated and can then be tracked on Anaplan

### Who should use this?
If your Anaplan project requires that integrations be run on demand to Anaplan and you are unable to use Anaplan CloudWorks. Python and terminal/command prompt basic knowledge is a must. Also you need to know how to use APIs and to write API calls in Python, to pull in files from customer data sources

### What does this repository contain
A library named as `anaplan` containing objects to login to Anaplan and create connections to models. It can run several transactional and bulk APIs required for integrations. Also included are a couple of python scripts to prepare the credentials for logging in (stored locally) and a file named `run.py` containing the template used in the example. There is also a CSV file named as core_file.csv containing some sample data

***

## Setup guides

in this wiki, we cover the following setup guides:

1. [Anaplan Setup](https://github.com/EliteEPM/EasySync/wiki/A.-Anaplan-Setup)
1. [VM Setup](https://github.com/EliteEPM/EasySync/wiki/B.-VM-Setup-Guide)
1. [Understanding `run.py`](https://github.com/EliteEPM/EasySync/wiki/C.-Understanding-the-run.py-script)
1. [Script Persistence](https://github.com/EliteEPM/EasySync/wiki/D.-Script-Persistence)
