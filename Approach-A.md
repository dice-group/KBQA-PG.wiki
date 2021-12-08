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
Put these two directories under KBQA/appA/data/your_model_name/ and change `args.input='data/qald8'` in line 144 in `interpreter_pt_model.py` to `args.input='data/your_model_name'`. Then, build the docker image again using `docker-compose build` and start the server using `docker-compose up`. 

## depolyment in VM
The additional step to depoly it locally is to send the model to send the model to our VM: kbqa_mngr@kbqa-pg.cs.upb.de. I used [sftp](https://docs.oracle.com/cd/E26502_01/html/E29001/remotehowtoaccess-14.html) to transfer the model to KBQA/appA/data/qald8. _(Tipp: )_

# Gerbil evaluation
