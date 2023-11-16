# 1. Get the practice branch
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

# 2. Examine the back-end code

This part guide you through the back-end and the front-end code


## 2.1 The server router

_**Implementation file**_: IMS/gik-api/src/routers/router.go

Corresponding code snipet:

```golang
// Set up donor router
donorsApi := r.Group("/donor")
{
	donorsApi.Use(middleware.AuthMiddleware())
	donorsApi.Use(middleware.AdvancedLoggingMiddleware())
	donorsApi.GET("/list", donor.ListDonor)
	donorsApi.PUT("/add", donor.AddDonor)
	donorsApi.DELETE("/delete", donor.DeleteDonor)
	donorsApi.PATCH("/update", donor.UpdateDonor)
}
```
## 2.2 The APIs implementation

_**Implementation file**_: IMS/gik-api/src/routers/donor/donor.go

### 2.2.1 Create a Donor
Examine the `donorInfo` struct and the `AddDonor ` function

### 2.2.2 Retrieve the list of Donors
Examine the `ListDonorResponse` struct and the `ListDonor` function


### 2.2.3 Update a Donor
Examine the `donorInfo` struct and the `UpdateDonor ` function


### 2.2.4 Delete a Donor
Examine the `DeleteDonor ` function


# 3. Examine the front-end code

**_Implementation file:_** IMS/gik-dashboard/src/components/dashboard/Donors.tsx

## 3.1 Starting point to examine the code:

function: `DonorManager`

```typescript
export const DonorManager = () => { ... }
```
## 3.2 Front-end implementations of each CRUD operations

### 3.2.1 Create a Donor
Examine the `CreateDonorModal `function

### 2.2.2 Retrieve the list of Donors

Examine these two functions

* `DonorComponent`
* The local `fetchDonors ` function, within the `DonorManager ` function


### 2.2.3 Update a Donor
Examine these two functions
* UpdateDonorModal
* The local `doUpdate ` function, within the `DonorComponent ` function


### 2.2.4 Delete a Donor
Examine the local `doDelete`function, within the `DonorComponent ` function

# API Description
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

### 4.2 Retrieve Donor
* Endpoint: GET /donor/list/{name}{phone}{email}{address}
* Request:
    * URL Parameter: 
        * {name} (string, optional): approximate donor name (for example: "art" can be used to list donor names likes "Xalmart, Yalmart, Zalmart, etc.)
        * {phone} (string, optional): approximate donor telephone number (for example: "647-001" can be used to list donor names likes 647-001-123, 647-001-321, etc.)
        * {email} (string, optional): approximate donor email address (for example: "gmail.com" can be used to list donor names likes "Xalmart@gmail.com, Yalmart@gmail.com, Zalmart@gmail.com, etc.)
        * {address} (string, optional): approximate donor name (for example: "street" can be used to list donor names likes "111 Xala street, 11 Yala street, 1 Zala street, etc.)
* Response:
    * Success (200 OK): { "message" : "Donor data retried", data: list of the donors, with 4 corresponding field, in the json format }
    * Error (500 Unable to retrieve donors): { "error": "Unable to retrieve donors." }

### 4.3 Update Donor
* Endpoint: PATCH /donor/update/{id}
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


### 4.4 Delete Donor
* Endpoint: DELETE /donor/delete/{id}
* Request:
    * URL Parameter: {id} (number, required): The ID of the donor to delete.
* Response:
    * Success (200 Donor deleted): {"message" : "Donor deleted."}
    * Error (400 Invalid Donor): { "error": "Invalid donor." }
    * Error (500 Unable to delete donor): { "error": "Unable to delete donor." }

