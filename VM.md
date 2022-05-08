We have a virtual machine (VM) under the address kbqa_mngr@kbqa-pg.cs.upb.de
The VM is mainly used to host the web service.

# Folder structure
In the home directory, we have the following folders:

## actions-runner
Contains a GitHub Actions runner for general purpose.
## anaconda3 
## backup 
## dataset 
## dbpedia_logs 
## develop
Hosting of dev builds.
### actions-runner 
Contains a GitHub Actions runner handling the dev deployment. 
### resources
The resources folder used by the dev deployment. 
## kbqa 
Contains a clone of the kbqa folder of this repository.
## master 
Hosting of release builds.
### actions-runner 
Contains a GitHub Actions runner handling the master / release deployment. 
### resources
The resources folder used by the release deployment. 
## nspm 
## resources 
The general resources folder. Currently used by the dev and master deployment.
## test