# Installing the required setup to run this project 

Clone the repository to your local environment by the running the below command in your terminal.

`git clone https://github.com/saipavan10-git/COVID-19-Vaccination-Portal.git`

## FrontEnd
The frontend requires Node JS (version 14.17.1 and above) installed in your environment.
* You can download Node JS from [here](https://nodejs.org/en/download/) and follow the instructions to complete the installation.
* You can verify the installation by copying these command and running them in your terminal 
`node -v and npm -v`.
* Also, the above commands will run if you have an existing installation of Node JS. 

Now in the directory where you cloned this repository open a terminal and run the following commands

* `cd covid-tracker`
* `npm install`
The _npm install_ command installs the required packages, dependencies and creates a react app.
* To run the app you can simply execute this command
`npm start` then a local server that hosts the react app is started.

## Backend
Backend for this project requires installing Go(v 1.17.6) and SQLite3 database in your local environment.
* You can download Go from [here](https://go.dev/dl/) and follow the instructions to complete the installation.
* You can verify the installation by copying this command and running it in your terminal 
`go version`.
* Also, the above command will run if you have an existing installation of Go. 

A C/C++ compiler GCC is also required for the backend to run. 
* To install GCC on your windows machine follow the instructions [here](https://code.visualstudio.com/docs/languages/cpp#_example-install-mingwx64).

Once you have both Go and GCC installed run the following commands in a terminal where you cloned this repository 
* `cd api`
* `go run main.go`