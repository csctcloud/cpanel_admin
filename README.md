# cPanel Management
A set of utility scripts to bulk manage cPanel accounts/domains.


## How to use it
1. Install Python 3
3. Clone this repository `git clone https://github.com/csctcloud/cpanel_admin.git` and change directory
4. Install virtualenv `python -m pip install virtualenv`
5. Create a new virtual environment `python -m venv .venv`
6. Activate the virtual environment `.venv\Scripts\activate.bat`
7. Install python packages `pip install -r requirements.txt`
8. Create an API token ("Manage API Tokens" on the WHM panel) - this needs to be created whilst logged in with the user that you want to own the newly created accounts. Select the 'Account Management' permissions, and also the 'Package Access' permissions if you want to use root-owned packages.
9. Copy the example environment variable file (`.env.example`) to `.env` and set:
    * `WHMSERVER` to the panel server address
    * `WHMPORT` to 2087
    * `WHMUSER` to the user you made the API token under
    * `WHMTOKEN` to the API token
10. Create csv file with users to be added, using the format below
11. Activate the virtual environment (`.venv\Scripts\activate.bat` on Windows)
12. Call the script to create accounts, using the csv file and name of the cPanel packaged to make them with: e.g. `python create_accounts.py --debug --plan 2023_students new_accounts.csv`
13. Check csv files in output folder for successful/unsuccessful account creations
14. Revoke API token once finished

## Creating Accounts
```
usage: create_accounts.py [-h] [--output] [--plan PLAN] [--debug] input

bulk add accounts to cPanel

positional arguments:
  input                 csv file to load input usernames and emails from

optional arguments:
  -h, --help            show this help message and exit
  --plan PLAN, -p PLAN  the cPanel plan (package) to create the account with
  --debug, -v           print debug messages to the terminal
```

### csv file spec
| *username* | *email*                 |
| ---------- | ----------------------- |
| t1-test    | tom-test@live.uwe.ac.uk |
| etc.                                 |

## SSL functions

### csv file spec
| *username* | *domain*               |
| ---------- | ---------------------- |
| t1test     | t1test.panel.uwe.ac.uk |
| etc.                                |

### Update SSL Certificates
```
usage: update_ssl.py [-h] [--redirect] [--debug] pem_file accounts_file

bulk update SSL certificates on cPanel accounts

positional arguments:
  pem_file        PEM file to load key and certificate(s) from
  accounts_file   csv file to load accounts from (username and domain required)

optional arguments:
  -h, --help      show this help message and exit
  --redirect, -r  enable http->https redirection on domains
  --debug, -v     print debug messages to the terminal
```

### Check SSL certificate expiry dates
```
usage: ssl_expiry.py [-h] input

Check SSL expiry date on domains in a csv file

positional arguments:
  input       csv file to load domains from

optional arguments:
  -h, --help  show this help message and exit
  ```
