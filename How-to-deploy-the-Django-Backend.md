## Deploy the Django Project locally

### Create and activate a virtual environment
run <code>pip install pipenv</code>
followed by <code>pipenv shell</code>

or for windows 

run <code>py -m pip install pipenv</code>
run <code>py -m pipenv shell</code>

### Install all dependencies

<code>pip install -r requirements.txt</code> for python 2.x

<code>pip3 install -r requirements.txt</code> for python 3.x (in case multiple versions are installed)

### For updating requirements.txt
 
<code>pip freeze > requirements.txt</code>

### Run Server

> make sure migrations have been made and applied

run <code>python manage.py runserver YOUR_LOCAL_IP_ADDRESS:8000</code>

or on Windows

run <code> py manage.py runserver YOUR_LOCAL_IP_ADDRESS:8000</code>

