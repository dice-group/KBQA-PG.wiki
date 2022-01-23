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
Put these two directories under KBQA/appA/data/your_model/ and change `args.input='data/qald8'` in line 144 in `interpreter_pt_model.py` to `args.input='data/your_model'`. Then, build the docker image again using `docker-compose build` and start the server using `docker-compose up`. 

## depolyment in VM
The additional step to depoly it locally is to send the model to send the model to our VM: kbqa_mngr@kbqa-pg.cs.upb.de. I used [sftp](https://docs.oracle.com/cd/E26502_01/html/E29001/remotehowtoaccess-14.html) to transfer the model to KBQA/appA/data/qald8. _(Tipp1: use `put -r folder_name` to transfer a whole directory. Tipp2: create pickle_objects and training_checkpoints first and put model in them directly, because the folder is not transfered, but only the files in it, even with `-r`)_

Then, change `args.input` in interpreter to 'data/your_model'. 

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