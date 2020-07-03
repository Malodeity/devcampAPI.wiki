Create the backend for a bootcamp directory website. The front/UI is not the main thing at the moment. All the functionality bellow will be fully implemented in this project


Bootcamps
1.	List all bootcamps in the database
•	Pagination
•	Select specific fields in result
•	Limit number of results
•	Filter by fields
2.	Search bootcamps by radius from a zipcode
•	Use a geocoder to get the exact location and coordinates from a single address field
3.	Get single bootcamp 
4.	Create new bootcamp
•	Authenticated users only 
•	Must have the role “publisher” or “admin”
•	Only one bootcamp per publisher (admins can create more)
•	Field validations via Mongoose
5.	Upload a photo for bootcamp
•	Owner Only
•	Photo will be uploaded to local filesystem
6.	Update Bootcamps
•	Owner Only
•	Validation on update
7.	Delete Bootcamp
•	Owner Only
8.	Calculate the average cost of all courses for a bootcamp
9.	Calculate the average rating from the reviews for a bootcamp


Courses

1.	List all course for bootcamp
2.	List all courses in general
•	Pagination, filtering, etc
3.	Get single Course
4.	Create new Course
•	Authenticated users only
•	Must have the role “publisher” or “admin”
•	Only the owner or an admin can create a course for a bootcamp
•	Publishers can create multiple courses
5.	Update course
•	Owner Only
6.	Delete Course
•	Owner Only


Reviews
1.	List all reviews for a bootcamp
2.	List all the reviews in general
o	Pagination, filtering, etc
3.	Get a single review
4.	Create a review
o	Authenticated users only
o	Must have the role “user” or “admin” (no publishers)
5.	Update Review
o	Owner only
6.	Delete Review
o	Owner only


Users & Authentication

1.	Authentication will be ton using JWT/cookies
o	JWT and cookie should expire in 30 days
2.	User Registration
o	Register as a user or publisher,
o	Once registered, a token will be sent along with a cookie (token = xxx)
o	Passwords will be hashed
3.	 User Login
o	User can login with email and password
o	Plain text password will compare with stored hashed password
o	Once logged in, a token will be sent along with a cookie 
4.	User logout
o	Cookie will be sent to set token = none
5.	Get User
o	Route to het the currently logged in used (via token)
6.	Password Reset (Lost Password)
o	User can request to reset password
o	A hashed token will be mailed to the users registered email address
o	A put request can be made to the generated url to reset password 
o	The token will expire after 10 minutes 
7.	Update User Info
o	Authenticated User Only
o	Separate route to update password
8.	User CRUD
o	Admin Only
9.	Users can only be made admin by updating the database field manually

Security

1. Encrypt passwords and reset tokens
2. Prevent cross site scripting – XSS
3. Prevent NoSQL injections
4. Add a rate limit for requests of 100 requests per 10 minutes
5. Protect against http param pollution
6. Add headers for security (helmet)
7. User cors to make API public (for now)

Documentation

1. Using Postman to create documentation
2. Use docgen to create HTML file from Postman
3. Add html files as the / route for the api
