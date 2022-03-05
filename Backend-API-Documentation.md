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


