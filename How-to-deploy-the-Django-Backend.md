## Deploy the Django Project locally

### Install all dependencies

<code>pip install -r requirements.txt</code> for python 2.x

<code>pip3 install -r requirements.txt</code> for python 3.x (in case multiple versions are installed)

### Run Server

> make sure migrations have been made and applied

run <code>python manage.py runserver YOUR_LOCAL_IP_ADDRESS:8000</code>