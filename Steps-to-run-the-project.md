# Steps to run the project 

## Cloning the repo

Clone the repository to your local environment by the running the below command in your terminal.

`git clone https://github.com/saipavan10-git/COVID-19-Vaccination-Portal.git`

Now in the directory where you cloned this repository open a terminal and run the following commands

## To run frontend
* `cd covid-tracker`
* `npm install`
The _npm install_ command installs the required packages, dependencies and creates a react app.
* To run the app you can simply execute this command
`npm start` then a local server that hosts the react app is started.

## To run backend
Once you have both Go and GCC installed run the following commands in a terminal where you cloned this repository 
* `cd api`
* `go run .`

If you are facing any issues with connections to the backend install [this](https://chrome.google.com/webstore/detail/allow-cors-access-control/lhobafahddgcelffkeicbaginigeejlf) plugin to your chromium browser.

## To run cypress testing for frontend 
To install cypress on your local environment refer 
[this](https://chrome.google.com/webstore/detail/allow-cors-access-control/lhobafahddgcelffkeicbaginigeejlf)
* `cd covid-tracker`
* `npx cypress open`

## To run unit tests for backend
* `cd api`
* `go test`