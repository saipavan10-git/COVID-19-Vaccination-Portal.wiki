# Retrieve All Vaccines

`URL: <base_url>/v1/vaccines`

Request Method: `GET`

Response format: array of JSON objects that represent all vaccination data inside vaccine database. All of vaccines are ordered with ID ascending order. These arrays will be first populated when user reload this page. 

Possible Response status: 200, 400

Example: `(Status 200)`
```
[
      {
		`ID:         id,`
		`Name:       "Pfizer",`
		`VaccineNum: 1,`
		`State:      "Florida",`
		`ZipCode:    32835,`
	}
]
```

# Retrieve Single Vaccine (WIP front end)

`URL: <base_url>/v1/vaccine/:id`

Request Method: `GET`

Response format: array of JSON objects that represent single vaccination data inside vaccine database. “id” attribute inside URL is retrieving vaccine ID from database.

Possible Response status: `200, 400`

```
[
{
		`ID:         id,`
		`Name:       "Pfizer",`
		`VaccineNum: 1,`
		`State:      "Florida",`
		`ZipCode:    32835,`
	}
]
```

# Post vaccination booking details

`URL:<base_url>/ v1/booking`

Request Method: `POST`

Response format: array of JSON objects that represent single vaccination data inside vaccine database. When user clicked on “book” for a specific vaccine, these data will send to backend.

Possible Response status: 200, 400, 404

Example: (Status 200):
```
[
{
		`ID:         id,`
		`Name:       "Moderna",`
		`VaccineNum: 3,`
		`State:      "New York",`
		`ZipCode:    11355,`
	}
]
```

# Server Testing

`URL:<base_url>/status`

Request Method: `GET`

Possible Response status: `200, 404`

Description: This is a backend test to see if the server is running correctly. 

# Check if user is logged in or not for booking vaccination

`URL: <base_url>/v1/receive`

Request Method: `POST`

Description : Response format: array of JSON objects that contains an email. 

This API is used to check if user is signed in or not; If user is signed in, this email will not be empty, thus it allows user to book vaccination; if not, this email will be empty, return “user not found”.

Possible Response status: `200 (OK)`, `400 (Bad Request)`, `404 (Not Found)`

```
Example: (Status 200):

[
{
		“Email” : test@gmail.com,
	}
]
```


# Get user appointment

`URL: <base_url>/v1/appoint`

Request Method: `GET`

Response format: array of JSON objects that contains vaccine ID, Name, Vaccine dose num, state and Zip code.
 
Description: The server will receive user email and user info, then search this information in database. After it finds appointment data, return them to front end.

Possible Response status: `200 (OK)`, `400 (Bad Request)`, `404 (Not found)`

Example: `(Status 200)`

```
[
{
		ID:         id,
		Name:       "Pfizer",
		VaccineNum: 1,
		State:      "Florida",
		ZipCode:    32835,
	}
]
```

# Search Code for booking

`URL: <base_url>/v1/searchCode`

Request Method: `POST`

Response format: array of JSON objects that contains a 6-digit number (string format). 

Description: This is used for searching appointment information. Once server gets this code, it will search in database to find data.

Possible Response status: `200 (OK)`, `400 (Bad Request)`, `404 (Not Found)`

Example: `(Status 200)`

```
[
{
		“search”:”123456”,
	}
]
```


# Pass the survey answers from front end to back end

`URL: <base_url>/v1/survey`

Request Method: `POST`

Response format: array of JSON objects that contains 12 answers to the survey questions from front end. When user click submit, it sends all answers to the database.

Possible Response status: `200 (OK)`, `400 (Bad Request)`, `404 (Not Found)`

Example: `(Status 200)`:
```
[
{
		“answer1” : “Florida”,
		“answer2” : “19-25”,
		“answer3” : “no”,
		“answer4” : “yes”,
		“answer5” : “no”,
		“answer6” : “yes”,
		“answer7” : “OR”,
		“answer8” : “no”,
		“answer9” : “no”,
		“answer10” : “5”,
                “answer11” : “5”,
                “answer12” : “This website is great!”,		
	}
]
```


# User Login

`URL: <base_url>/v1/login`

Request Method: `POST`

Response format: array of JSON objects that contains username (email format) and password. Password is hashed while storing into the database. Once backend receives the data, it tries to find corresponding email in the database; If it exists, checks for correctness; if not, return “user not found”.

Possible Response status: 200 (OK), 400 (Bad Request), 404 (Not Found)

Example: `(Status 200)`

```
[
      {
		“Email” : test@gmail.com,
		“Password” : “test123”,
      }
]
```


# User Sign Up

`URL: <base_url>/v1/test`

Request Method: `POST`

Response format: array of JSON objects that contains first name, last name, password, and email address. Once backend receives data, it will check for error and store into database. Also, it hashes password just like login function.
Possible Response status: 200 (OK), 400 (Bad Request), 404 (Not found)

Example: `(Status 200)`

```
[
        {
		“FirstName”: “John”,
		“LastName” : “Doe”,
		“Password” : “ JohnDoe123”,
		“Email” : Johndoe@gmail.com,
	}
]
```

# User Profile

`URL:<base_url>/ v1/user`

Request Method: `GET`

Response format: array of JSON objects that prints single user with all its necessary data (first name, last name, password and email). These data will be displayed on user profile page.

Possible Response status: 200 (OK), 400 (Bad Request), 404 (Not found)

Example: `(Status 200)`

```
[
       {
		“FirstName”: “John”,
		“LastName” : “Doe”,
		“Password” : “ JohnDoe123”,
		“Email” : Johndoe@gmail.com,
	}
]
```

# Logout

`URL:<base_url>/v1/logout`

Request Method: `POST`

Possible Response status: 200 (OK), 400 (Bad Request)

Description: This api removes current http cookies locally. It logs out current user and allow new login.


# Get code after booking

`URL:<base_url>/v1/code`

Request Method: `GET`

Description: array of JSON objects that gives a randomly generated code to front end. This code will be displayed after user successfully booked vaccination.

Possible Response status: `200 (OK)`, `400 (Bad Request)`, `404 (Not Found)`

Example: `(Status 200)`

```
[
{
		“Search”:”123456”,
}
]
```


# Display Certificate information

`URL: <base_url>/v1/displayCert`

Request Method: `GET`

Description: Array of JSON objects that contains first name, last name, password, email address, vaccine name, dose num, zip code, state and search code. Server will return this information to front end for vaccine certification.

Possible Response status: `200 (OK)`, `400 (Bad Request)`, `404 (Not found)`

`Example: (Status 200)`

```
[
{
		“FirstName”: “John”,
		“LastName” : “Doe”,
		“Password” : “ JohnDoe123”,
		“Email” : Johndoe@gmail.com,
		“SSN”: “8865”,
		“BirthDate”: “Mar 31 1989”,
		“Vaccine_Name”: "Pfizer",
		“Vaccine_Num”: 1,
		“State”: "Florida",
		“Zip_Code”: 32835,

}
]
```

# User Profile

`URL:<base_url>/v1/updateUser`

Request Method: `POST`

Description: Array of JSON objects that updates single user with all its necessary data (first name, last name, password and email). After server receives these data, it will update on database at the same time. These data will be displayed on user profile page.

Possible Response status: `200 (OK)`, `400 (Bad Request)`, `404 (Not found)`

`Example: (Status 200)`

```[
{
		“FirstName”: “John”,
		“LastName” : “Doe”,
		“Password” : “ JohnDoe123”,
		“Email” : Johndoe@gmail.com,
	          “SSN”: “8865”,
		“BirthDate”: “Mar 31 1989”,

}
]
```

# Delete Vaccination Booking 

`URL:<base_url>/v1/deleteBooking`

Request Method: `POST`

Possible Response status: `200 (OK)`, `400 (Bad Request)`

Description: This API deletes booking information when user wants to cancel booking. Server will get a vaccine ID from front end. This booking information will reappear on available booking list after its done.

```
Example:
[
{
		ID:         id,
}
]
```


# Post Admin login information

`URL: <base_url>/v1/AdminLogin`

Request Method: `POST`

Response format: array of JSON objects that contains an email and a password. This is used for admin login. Email and password will go to backend and check with database. 

Possible Response status: `200 (OK)`, `400 (Bad Request)`, `404 (Not found)`

Example: `(Status 200)`
```
[
{
		“email” : “admin@covibook.com”,
		“password” : “123456
	}
]
```



# Add new Vaccines from admin to database


`URL: <base_url>/v1/newvacs`

Request Method: `POST`

Response format: array of JSON objects that contains vaccination information. This is used for admin to put more vaccination data into the database. 

Possible Response status: `200 (OK)`, `400 (Bad Request)`, `404 (Not found)`

Example: `(Status 200)`

```
[
{
		“num”: 3,
		“name”: "Pfizer",
		“vaccineNum”: 1,
		“state”: "Florida",
		“zipCode”: “32835”,
                "Availability: 1",
	}
]
```