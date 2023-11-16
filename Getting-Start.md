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
```

The result should be as follows, with the * symbol indicates that we are in the donor-crud-practice branch
```
* donor-crud-practice
main
```

Create the new test branch from the **_donor-crud-practice branch_**

```
git branch my-donor-crud-practice
```

Switch to this branch

```
git checkout my-donor-crud-practice
```

Verify if it is the correct **test** branch
 ```
git branch
```

The result should be as follows, with the * symbol indicates that we are in the **my-donor-crud-practice** branch

```
* my-donor-crud-practice
donor-crud-practice
main
```

**Now, you are free to modify the _my-donor-crud-practice_** branch.

In case that there are a lot of errors and you want to go back to the original version, there are two possibilities:

### Posibility-1: Create a new branch from the original donor-crud-practice, in this case, all the works you have done are saved in the **_my-donor-crud-practice_** branch

Return to the donor-crud-practice branch
 ```
git checkout donor-crud-practice
 ```
Create the new test branch from the **_donor-crud-practice_**  branch, for example:

```
git branch donor-crud-practice-16Nov2023
```

Switch to this branch

```
git checkout donor-crud-practice-16Nov2023
```


### Posibility-2 Go back to the original of your branch, in this case all the works you have done will not be saved
```
git reset --hard HEAD  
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

## The front-end interface

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/fd03b7e5-7371-4fda-8739-44dbefb6989b)

