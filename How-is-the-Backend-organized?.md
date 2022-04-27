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
* objects: sets RestaurantQuerySet as manager, a manager is the interface through which database query operations are provided to Django models


