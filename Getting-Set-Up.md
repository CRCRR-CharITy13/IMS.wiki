# Understanding the project

We have two parts to our project: the API and the front-end. The exact layout of files can be easily seen in the README file.

In the API we have several important elements:
- The router: the router is where we handle HTTP requests and route them to the correct function.
- The functions: Each function does a specific task and is put in a folder by what it works on. Most of the functions are directly tied with the database. The functions will return their own results, typically in the form of a JSON. Some functions take values, either in the form of queries or in the form of JSON.
- The database: we originally used a MySQL database, but recently added a SQLite database into the repository. We create an object to act as a wrapper for it which we pass to every function so that they can directly interact with the database.
- Middleware: it acts as a series of functions that need to be checked before a command can be processed. For instance, an authentication middleware ensures that any functions which use this middleware require that the user is signed-in in order to go through.

We have two packages that are critical for our application:
- Gin: this package is an HTTP framework which allows us to handle HTTP requests. It is really what does the routing for us. It also really helps to do the JSON elements and manage some errors. An excellent place to see some examples of purely Gin examples are the examples in the repository.
- GORM: this package stands for Golang ORM (object relational mapping). It helps create those connections and implement a database schema in an easy way. This includes creating associations and creating primary keys, etc.

In the front-end we have several important elements:
- The landing page, login, registration: These are a set of pages that handle the creation of a user (we use sign-up codes in order to help with the easy creation for new volunteers) and signing in.
- The dashboard: the most important page for our site. It is fairly simple, composed of a Navigation Bar and a Pane.
- The pane: the pane is a replaceable part of the dashboard and makes up the majority of it. The components folder contains the sections that we use (ex: the transactions page).
- The navigation bar: the side bar which allows us to move through different panes.
- Modals: you can look up and read about modal windows. Effectively they are a window that often is like a pop-up, greying out the background and giving some additional functionality. A good example is the item creation modal, which allows us to fill in a few fields and create an additional item without having to enter another page.

The most important package for the front-end is:
- Mantine: it is a package that helps create components in an easy web. This includes text inputs, modals, pagination components, etc.

# Setting up workspace

1. Have Go, Yarn installed
- Yarn is installed through NPM
- Yarn is not mandatory to install as most of the commands used can be replaced with npm commands

We now need to install all the required packages.

2. Run “yarn install” in _gik-dashboard_ to generate node_modules
- node_modules is a folder which contains all the packages required.
- It should be noted that we will have issues still, as there is no API connected
    - Clicking login will automatically directly you to the dashboard, but with no information

We now need to fix issues with the API. If we run “go run main.go” in _gik-api_ it will panic as there is not HOST or PORT. This needs up to add them to the .env file.

Note: due to how we are using it, the fetch command in the front-end requires us to set a URL to access the API. I will be using using the fake URL “gik-ims.com” which I will be adding in the /etc/hosts file.
- There are several ways to add something to the /etc/hosts files depending on your device. I add the following line:
127.0.0.1				gik-ims.com

3. Create a .env file based on the .env.example file in the _gik-api_. The .env file itself is excluded from GitHub due to the potential for private information being included (username and password of databases).
- 127.0.0.1:3001 should give a “404: Page not found” response
- You can now use that for testing HTTP requests

4. Create a .env file based on the .env.example file in _gik-dashboard_. This allows us to link the front-end to the back-end.

With that final step it actually works, we can run both the back-end and the front-end and login and go forward.

## Software

We use Visual Studio Code.

In Visual Studio Code we use these extensions:
- Go
- SQLite Viewer

You can add any additional extensions which help.

For testing HTTP requests, there are several different applications which do this and you are free to choose. We currently use Insomnia but it isn't necessary to stick to it.