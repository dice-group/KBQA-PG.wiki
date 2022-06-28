# Overview

Approach A uses [Neural SPARQL Machine](https://medium.com/liber-ai/what-is-a-neural-sparql-machine-c35945a5d278) to translate natural language question (English) to SPARQL query. 

# Preprocessing of data

## provided templates

## qald data set to templates

use generate_csv.py to convert a qald dataset or lcqald dataset to a dataset in csv format containing a column of question and a column of query with placeholders.
Since this conversion doesn't work perfectly, some prefixes may not be removed and some entities are not detected. A manual check afterwards could provide a better dataset. 

# depoly trained model

## model
Once the model is trained, there are several checkpoints folders, usually choose the latest one for deployment. 

## usage in local machine

## depolyment in VM
The develop branch is synchronized with `\kbqa` folder. 

The additional step to depoly it locally is to send the model to send the model to our VM: kbqa_mngr@kbqa-pg.cs.upb.de. 
You can use [sftp](https://docs.oracle.com/cd/E26502_01/html/E29001/remotehowtoaccess-14.html) to transfer the trained model to `/resources/approach_a/data`. Please create a repository for your new checkpoint named by checkpoint_[training_data] and store the checkpoint data there. 

_(Tipp: use `put -r folder_name` to transfer a whole directory or upload tar.gz file and unzip it in VM)_


Interpreter loads the checkpoint in `resources/approach_a/data/checkpoint`. 
Other checkpoints can be saved in VM as well. 

To switch to another checkpoint without losing existing checkpoint, do thing following step:
* `rm checkpoint/*` to remove the content in checkpoint repository
* `cp -a checkpoint_[training_data]/* checkpoint` to copy the wanted checkpoint data into checkpoint repository
* `docker kill $(docker ps)` to stop all running docker containers
* go to GitHub Actions and run deployment workflow once to restart all services


# Gerbil evaluation
## Configuration
* Gerbil webinterface: http://gerbil-qa.cs.upb.de:8080/gerbil/config
* Dataset: upload data set in qald json format
* System: http://kbqa-pg.cs.upb.de/dev/appA/

_Tipp: the server must be started following the previous instruction_

## Results

### 06.12.2021
http://gerbil-qa.cs.upb.de:8080/gerbil/experiment?id=202112060007

> model: trained with qald8 for 8 epochs

> test data set: qald-8-test

### 20.12.2021
http://gerbil-qa.cs.upb.de:8080/gerbil/experiment?id=202112200007

> model: nspm dbpedia spotlight version trained with all qald 8 and 9 train and test data for 100 epochs

> test data set: qald-8-test

### 23.01.2022
http://gerbil-qa.aksw.org/gerbil/experiment?id=202201230016
> model: nspm dbpedia spotlight version trained with 7000+ templates for 100 epochs

> test data set: qald-8-test

http://gerbil-qa.aksw.org/gerbil/experiment?id=202201230018

> model: nspm dbpedia spotlight version trained with 7000+ templates for 100 epochs

> test data set: qald-9-test

http://gerbil-qa.aksw.org/gerbil/experiment?id=202201230020

> model: nspm dbpedia spotlight version trained on 7000+ templates for 100 epochs

> fixed error caused by OFFSET and LIMIT

> test data set: qald-8-test 

### 19.05.2022
http://gerbil-qa.cs.upb.de:8080/gerbil/experiment?id=202205190000

> model: pegasus transformer trained on dataset with 7000+ templates

> test data set: qald-8-test 

http://gerbil-qa.cs.upb.de:8080/gerbil/experiment?id=202205190001

> model: pegasus transformer trained on dataset with 7000+ templates

> test data set: qald-9-test 

### 14.06.2022
http://gerbil-qa.cs.upb.de:8080/gerbil/experiment?id=202206140011

> model: pegasus transformer trained on qald8

> test data set: qald-8-test

### 17.06.2022
http://gerbil-qa.cs.upb.de:8080/gerbil/experiment?id=202206160007

> model: pegasus transformer trained on qald9

> test data set: qald-9-test

### 17.06.2022
http://gerbil-qa.cs.upb.de:8080/gerbil/experiment?id=202206170005

> model: pegasus transformer trained on qald9 (German)

> test data set: qald-9-test (German)

### 27.06.2022
http://gerbil-qa.cs.upb.de:8080/gerbil/experiment?id=202206270019

> model: pegasus transformer pre-trained on lcqald and fine tuned with qald8

> test data set: qald-8-test

### 27.06.2022
http://gerbil-qa.cs.upb.de:8080/gerbil/experiment?id=202206270048

> model: pegasus transformer pre-trained on lcqald and fine tuned with qald9

> test data set: qald-9-test