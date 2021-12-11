### Auth
* POST /signup
* POST /login
* POST /logout

### Spots
* GET/api/spots - display all spots
* GET/api/spots/:spotId - display a specific spot
* POST/api/spots - post a new spot
* PATCH/api/spots/:spotId - update an existing spot
* DELETE/api/spots/:spotId - delete an existing spot

### Bookings
* GET/api/spots/:spotId/bookings- display all bookings on a spot
* GET/api/bookings/:bookingId - display a specific booking (if owned by user)
* GET/api/users/:userId/bookings/ - display all bookings owned by user
* POST/api/spots/:spotId/bookings - make a new booking
* DELETE/api/bookings/:bookingId - delete a booking

### Reviews
* GET/api/spots/:spotId/reviews - display all reviews on a spot
* GET/api/reviews/:reviewId - display a specific review
* POST/spots/:spotId/reviews - post a new review
* DELETE/spots/:spotId/reviews - delete an existing review
