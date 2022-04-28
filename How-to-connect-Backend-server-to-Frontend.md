# Running Django dev server on your IP Address
To run it locally on your IP address
<code>python manage.py runserver YOUR_LOCAL_IP:8000</code>

# AxiosContext.js
In the AxiosContext.js file you must change the baseURL for both the authAxios and publicAxios. Set the baseURL to where your backend server is running. If you are running the server locally then it will be at <code>HTTP://YOUR_IP_ADDRESS:8000</code>

In the refreshAuthLogic function also change the URL to include the appropriate baseURL for your backend server

# Running Frontend Server
<code>yarn install</code>

<code>expo start</code>
