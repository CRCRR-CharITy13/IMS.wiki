# 1. Architecture

## 2. API Description

### 2.1. Introduction
The API provides CRUD operations for managing the donors of the inventory management system. Developers can use these endpoints to create, retrieve, update, and delete donor information.

### 2.2 Authentication
* If an user use the web-based front-end: login required
* If an user use an API platform, such as Insomnia or Postman: prelogin and login required 
### 2.3. Base URL
The base URL for these 4 CRUD API requests is:

`http://localhost:3001/donor/`

**Note**: the hostname and port can be varied based on the configuration of the application 

### 2.4. Supported Endpoints

#### 2.4.1 Create Donor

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

#### 2.4.2 Retrieve Donor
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

#### 2.4.3 Update Donor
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

#### 2.4.4 Delete Donor
* Endpoint: DELETE /donor/delete/{id}
* Request:
    * URL Parameter: {id} (number, required): The ID of the donor to delete.
* Response:
    * Success (200 Donor deleted): {"message" : "Donor deleted."}
    * Error (400 Invalid Donor): { "error": "Invalid donor." }
    * Error (500 Unable to delete donor): { "error": "Unable to delete donor." }

## 3. Front-end Implementation

### 3.1. Introduction
The Front-end utilizes the ReactJS framework to invoke the APIs for managing the donors of the inventory management system. End users can use create, retrieve, update, and delete donor by the front-end

### 3.3 Implementation file:

IMS/gik-dashboard/src/components/dashboard/Donors.tsx

### 3.3 Starting point to examine the code:

function: `DonorManager`

```typescript
export const DonorManager = () => { ... }
```

_**The corresponding interface**_
![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/fd03b7e5-7371-4fda-8739-44dbefb6989b)

## 3.2 Front-end implementations of each CRUD operations

### 3.2.1 Create a Donor
* Main function: `CreateDonorModal `

* Code snippet to invoke the `Create Donor` API

```Typescript
const response = await fetch(
            `${process.env.REACT_APP_API_URL}/donor/add`,
            {
                method: "PUT",
                headers: {
                    "Content-Type": "application/json",
                },
                credentials: "include",
                body: JSON.stringify(form.values),
            }
        );
``` 
* The modal dialog for creating a new donor

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/1327bb79-f02b-4e22-ab0e-9823c93c9eee)


### 3.2.2 Retrieve the list of Donors

* Corresponding functions

    * `DonorComponent`
    * The local `fetchDonors ` function, within the `DonorManager ` function

* Code snippet to invoke the `Retrieve Donor` API

```Typescript
const response = await fetch(
            `${process.env.REACT_APP_API_URL}/donor/list?name=${nameQuery}&address=${addressQuery}&phone=${phoneQuery}&email=${emailQuery}&address=${addressQuery}`,
            {
                credentials: "include",
            }
        );
``` 

* Default interface for listing donor and the corresponding information

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/70c40b4f-1fc5-41d1-a460-538a4f169ba0)

### 3.2.3 Update a Donor
Examine these two functions
* UpdateDonorModal
* The local `doUpdate ` function, within the `DonorComponent ` function


### 3.2.4 Delete a Donor
Examine the local `doDelete`function, within the `DonorComponent ` function

## The front-end interface

