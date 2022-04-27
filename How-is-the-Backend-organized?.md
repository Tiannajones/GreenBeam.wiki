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
