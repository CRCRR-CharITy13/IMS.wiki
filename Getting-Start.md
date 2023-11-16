# Get the practice branch
Update the current git

```
git pull
```

Switch to the **donor-crud-practice** branch

 ```
git checkout donor-crud-practice
 ```

Verify if it is the correct branch
 ```
git branch
* donor-crud-practice
main
```
# APIs
## 1. Introduction
The API provides CRUD operations for managing the donors of the inventory management system. Developers can use these endpoints to create, retrieve, update, and delete donor information.

## 2. Authentication
* If an user use the web-based front-end: login required
* If an user use an API platform, such as Insomnia or Postman: prelogin and login required 
## 3. Base URL
The base URL for these 4 CRUD API requests is:

`http://localhost:3001/donor/`

**Note**: the hostname and port can be varied based on the configuration of the application 

## 4. Supported Endpoints

### 4.1 Create Donor

* Endpoint: POST /donor/add
* Request:
   * name (string, required): The name of the donor.
   * phone (string, required): The telephone number of the donor.
   * email (string, required): The email of the donor.
   * address (string, required): The address of the donor.
* Response:
   * Success (200 Created): { "message" : "Donor successfully created.", data: json{name, phone, email, address} }
   * Error (400 Invalid field): { "error": "Invalid field." }
   * Error (500 Unable to create donor) : { "error" : "Unable to create donor"}

### 4.3 Update Donor
* Endpoint: PATCH /donor/{id}
* Request:
    * URL Parameter: {id} (number, required): The ID of the donor to update.
    * name (string, optional): The updated name of the product.
    * price (number, optional): The updated price of the product.
    * description (string, optional): The updated description of the product.
* Response:
    * Success (200 OK): { data: json{updated name, updated phone, updated email, updated address} }
    * Error (400 Invalid donor): { "error": "Invalid donor" }
    * Error (400 Invalid fields): { "error": "Invalid fields" }
    * Error (500 Unable to update donor): { "error": "Unable to update donor" }

## 5. Error Handling
The API returns appropriate HTTP status codes and error messages in case of invalid requests or server errors.

