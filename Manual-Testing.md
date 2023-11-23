# 1. Software
We use Postman, an API platform for building and using APIs

https://www.postman.com/

***Note:** For simplification, we download and install **Postman Desktop App**, and use the lightweight API client, without the need of creating **a free account**

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/d0693192-27e3-4d03-93d8-1b9fed7979c0)

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/2cd5c77e-c939-4be2-bb34-9e71a204166b)

# 2. Common Steps for Every APIs

## 2.1 Prelogin

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/0e1921cc-31c1-40a1-a66e-154366931551)

## 2.2 Login

_***Note:**_

* Fill the `verificationJWT` field with the data provided from the Prelogin step
* For the query parameter, set `remember=true`

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/3f41bf76-20b4-48e0-a716-d5930642b88f)


# 3. Example

Use the Update Donor APIs to update the Donor with ID=1
* The ID is specified as a query parameter
* The updated information is specified as JSON fields in the body

_**Ref:**_ See the APIs description for Donors in the following page:

https://github.com/CRCRR-CharITy13/IMS/wiki/Donors#2-api-description

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/e2370860-3346-4b49-a11b-fcf6d4f7cfbd)


