
## list of commands to install the theme

sudo nano /edx/app/edxapp/lms.env.json

### edit : "COMPREHENSIVE_THEME_DIR":"/edx/app/edxapp/themes/phileastheming",
### edit : "DEFAULT_SITE_THEME": "phileastheming", 

sudo nano /edx/app/edxapp/cms.env.json

### edit : "COMPREHENSIVE_THEME_DIR":"/edx/app/edxapp/themes/phileastheming",
### edit : "DEFAULT_SITE_THEME": "phileastheming", 
  

sudo /edx/bin/supervisorctl restart edxapp:

sudo -H -u edxapp bash

source /edx/app/edxapp/edxapp_env

cd ~/edx-platform/

cd ../themes/

git clone https://github.com/TheMOOCAgency/phileastheming.git

cd ~/edx-platform/

paver update_assets cms --settings=aws

paver update_assets lms --settings=aws

exit 

sudo /edx/bin/supervisorctl restart edxapp:



