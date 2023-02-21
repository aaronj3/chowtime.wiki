# Backend Routes 

## HTML 
`GET / ` - home page of the app 

## API


### users 
`POST /api/users` - signs up a user, logs them in, and renders the home page

`GET /api/users/:id` - shows the logged-in user's profile page

`PATCH /api/users/:id` - allows the user to edit their profile



### sessions
`POST /api/session ` - logs in the user and renders the home page 

`DELETE /api/session ` - logs out a user and renders the home page


### reservations 
`POST /api/reservation` - creates a new reservation for the logged-in user

`GET /api/reservations` - gets an index of all of a user's reservations

`GET /api/reservation/:id` - shows details of a user's reservation

`PATCH /api/reservation/:id` - allows the user to edit a reservation

`DELETE /api/reservation/:id` - allows the user to delete a reservation



### reviews 
`POST /api/restaurant/:restaurant_id/review` - allows a user to make a review for a restaurant

`GET /api/review/:id` - shows details of a user's review

`GET /api/reviews/` - shows all the reviews for a particular restaurant 

`PATCH /api/review/:id` - allows the user to edit a review

`DELETE /api/review/:id` - allows the user to delete a review





