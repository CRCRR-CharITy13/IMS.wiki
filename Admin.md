All functions in this class require the user be an admin (see router).

## Users

### ListUsers
Function that returns a list of all users

> **Arguments:**
>
> _None_

### ListAdminsAndNonAdmins
Function that returns a pair of lists with admins and non-admins

> **Arguments:**
>
> _None_

### EditAdmins
Update the admins and non-admins.

> **Arguments:**
>
> [][]{String ID: value, String Name: label}

### DeleteUser
Delete a given user.

> **Arguments:**
>
> int user_id: the ID of the user to be deleted

## Signup Codes

### GetSignupCodes
Get all the signup codes.

> **Arguments:**
>
> int page: the page that is being shown.

### CreateSignupCode
Create a new signup code

> **Arguments:**
>
> String username: the username of the user to be created.

### ToggleSignupCode
Create a new signup code

> **Arguments:**
>
> String code: the code of the signup code to be toggled.

### DeleteSignupCodes
Delete a signup code

> **Arguments:**
>
> int user_id: the ID of the user associated with a signup code.