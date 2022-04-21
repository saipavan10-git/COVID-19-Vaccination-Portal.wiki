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
