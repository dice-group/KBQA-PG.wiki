# Overview

Approach A uses [Neural SPARQL Machine](https://medium.com/liber-ai/what-is-a-neural-sparql-machine-c35945a5d278) to translate natural language question (English) to SPARQL query. 

# Preprocessing of data

## provided templates

## qald data set to templates

## templates to data set


# depoly trained model

## model
Once the model is trained by the learner, you will see two new directories: pickle_objects and training_checkpoints, which contain the trained model. 

## usage in local machine
Put these two directories under `KBQA/resources/approach_a/data/your_model/` and change `model_dir` and `input_dir` in interpreter to `data/your_model`.

In `kbqa/docker-compose` the volumes are defined. For local we need `- ./resources/approach_a/data:/data` and comment `- ${RESOURCE_PATH}/approach_a/data:/data`.

Then, build the docker image again using `docker-compose build` and start the server using `docker-compose up`. 

## depolyment in VM
The develop branch is synchronized with `\kbqa` folder. 

The additional step to depoly it locally is to send the model to send the model to our VM: kbqa_mngr@kbqa-pg.cs.upb.de. 
You can use [sftp](https://docs.oracle.com/cd/E26502_01/html/E29001/remotehowtoaccess-14.html) to transfer the trained model to `/resources/approach_a/data`. 

_(Tipp: use `put -r folder_name` to transfer a whole directory.)_

Then, change `model_dir` and `input_dir` in interpreter to `data/your_model`. 

Finally, build new docker image and start the server. 

# Gerbil evaluation
## Configuration
* Gerbil webinterface: http://gerbil-qa.cs.upb.de:8080/gerbil/config
* Dataset: upload data set in qald json format
* System: http://kbqa-pg.cs.upb.de/appA/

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

> model: nspm dbpedia spotlight version trained with 7000+ templates for 100 epochs

> fixed error caused by OFFSET and LIMIT

> test data set: qald-8-test 