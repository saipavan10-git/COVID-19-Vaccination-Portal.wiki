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
