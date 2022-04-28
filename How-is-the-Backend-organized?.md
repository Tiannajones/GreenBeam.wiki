# Overview
1. Django app called <code>app</code>
2. Django app called <code>users</code>
3. Django project called <code>project</code>

# App (Django App)
## Models (Database Tables and Queries)
### YelpRestaurant
Database table that stores information about each restaurant
#### Fields in table:
* business_id (primary key): uniquely identifies each restaurant, retrieved from Yelp
* name: name of the restaurant, retrieved from Yelp
* yelp_rating: yelp rating of restaurant, retrieved from Yelp
* phone_number: phone number of restaurant, retrieved from Yelp
* latitude: latitude of restaurant, retrieved from Yelp
* longitude: longitude of restaurant, retrieved from Yelp
* address: retrieved from Yelp
* city: retrieved from Yelp
* state: retrieved from Yelp
* country: retrieved from Yelp
* zip code: retrieved from Yelp
* image_url: one image that Yelp allows us to use
* yelp_url: URL that links to the restaurant on Yelp
* distance: initially set to 0.00
* categories_alias: category names but with '_' and shortened notation, retrieved from Yelp
* categories_title: full category names, retrieved from Yelp
* objects: sets RestaurantQuerySet as manager, Manager is the interface through which database query operations are provided to Django models

### SustainabilityRating
Database table that keeps track of the sustainability rating of each restaurant
#### Fields in table:
* business_id (primary key): uniquely identifies each restaurant, needs to become OnetoOneField that is connected to YelpRestaurant model
* all_question_results: a string of 76 digits, each digit represents a question response (1 = Yes, 0 = No, 2 = No Response), all are defaulted to 2
* sus_rating: the final sustainability rating, defaults to 'NR'

### RestaurantQuerySet
This is the Manager of YelpRestaurant, it creates queries of the YelpRestaurant table that are then displayed in views.py
#### Queries:
* locations_near_x_within_y_km: updates distance in YelpRestaurant model for each restaurant by using the Haversine Equation, orders restaurants by distance.
* get_restaurant: gets all the information stored in YelpRestaurant for a specific restaurant by searching with business_id
* general_search: filters all restaurants based on if the user's search containing name or categories_alias or categories_title
* category_restaurants: filters all restaurants based on the user's search containing categories_alias or categories_title

## Serializers
"Serializers allow complex data such as querysets and model instances to be converted to native Python datatypes that can then be easily rendered into JSON, XML or other content types. Serializers also provide deserialization, allowing parsed data to be converted back into complex types, after first validating the incoming data" -Django Docs

#### Serializer for each table in models.py:
* YelpRestaurantSerializer
* YelpCategoriesSerializer
* SusRatingSerializer

## Views
"A view function, or view for short, is a Python function that takes a web request and returns a web response" -Django Docs

We used viewsets imported from the Django Rest Framework. These handle GET and POST requests
#### Viewsets:
* YelpRestaurantViewSet:returns all the restaurants in the YelpRestaurant model
* RestaurantListViewSet: returns the restaurants close to the user that are inside the radius defined
* SoloRestaurantViewSet: returns a specific restaurant by specifying its business_id
* SearchNameViewSet: returns all the restaurants that contain what was searched in the name field
* CategoryViewSet: returns all the restaurants that contain what was searched in the categories_alias or categories_title

We used two views that only handled GET requests
#### Views:
* add_all_restaurants_to_model: add all restaurants from Yelp API data to YelpRestaurant model
* delete_all_restaurants_to_model: delete all data in models

## URLS
Contains all the URLs that display the Views and ViewSets defined above. These are the endpoints that clients can reach to access data from the backend

Also contains endpoints for retrieving an access and refresh token. The client must provide a username and password that is acceptable in order to retrieve the tokens. There is also another endpoint that provides the client with another access token if the refresh token is still valid

## yelp.py
Makes a call to the Yelp API and retrieves all information about however many restaurants are requested. There is a function called <code>restaurants_in_radius(latitude,longitude,radius,amount,offset)</code> that recursively calls itself until all information requested is gathered.

## daily.py
The <code>populateData()</code> function uses the function in yelp.py to populate our database with the obtained from Yelp. It adds the Yelp data to our YelpRestaurant table and our YelpCategories table. It also adds each restaurant to our SustainabilityRatingModel. The <code>populateData()</code> function is supposed to be called at the beginning of the day to populate the database for users to access while the <code>deleteData()</code> function is supposed to be called at the end of the day due to the restrictions that Yelp sets on us.

# Users (Django App)
Contains the custom user model and has the capability to create a superuser and a normal user. This app also contains one URL that allows the client to register by providing a first name, user name, and password. This is essential for being able to give out access and refresh tokens to users.

# Project (Django Project)
Contains the settings.py file which holds all the settings of the project. It also has the root urls.py file which then directs to the other urls.py files. 

