This Lab was broken down into 3 Portions (+ a reflection)

*  Creating a Github app

* Setting up the Flask App

* Setting up Github and Flask on AWS


***
## Creating my Github app

* First I went to "Settings" > then "Developer Settings"

* From here, I went to the "OAuth Apps" section where there is an option to "Register a new application"

* This should prompt you with a registration page where you fill in the name of your application, it's homepage URL, a description, and the authorization callback URL.

## Secrets

* From my newly created O-Auth application (selected in Github menu of active Oauth applications) I pressed "Generate new client secret"

* I then copied the secret over to my xubuntuwan machine.

## Flask App

* To start I installed the following:

```sudo apt update -y
sudo apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev -y
sudo apt install python3.10-venv -y
pip3 install virtualenvwrapper```


