This document is for tester to perform two types testing: 

* User Acceptance Testing (UAT)
* API Testing (Backend Integration Testing)

_**Prerequisite:**_ Your computer need to be ready to run the whole IMS application, both the backend and the frontend parts. All the preparation can be found in the [[Getting-Set-Up]] page.

_***Assumption:**_ 

* The following instructions assume that the tester uses a computer with Windows 10. For other operating systems such as Linux, iOS, etc. there would be slightly differences.
* You need to test the branch named "donor-update-change-credit", which already committed to the github repository of the team.

# 1. Getting the targeted branch

* Open the command prompt

<img src="https://github.com/CRCRR-CharITy13/IMS/assets/21689940/de855f27-956a-453a-9522-2bed68ef11a4" width="256">

* Change to the directory of the application, assuming that it is `working\IMS`

```
cd working\IMS
```

Update the current git

```
git pull
```

Switch to the **donor-update-change-credit** branch

 ```
git checkout donor-update-change-credit
 ```

Verify if it is the correct branch
 ```
git branch
```

The result should be as follows, with the * symbol indicates that we are in the donor-crud-practice branch
```
* donor-update-change-credit
main
```

# 2. User Acceptance Testing (UAT)

## 2.1. Launch the backend part

Open a command prompt, change to the backend folder

```
cd IMS\gik-api
```

Execute this command

```
go run main.go
```

The command prompt should be as follows:

<img src="https://github.com/CRCRR-CharITy13/IMS/assets/21689940/18d2ea9a-335a-4e91-9009-bf65c38df9c9" width=512>


## 2.2. Launch the frontend part

Open a new command prompt, different from the one that is running the backend part, change to the frontend folder

```
cd IMS\gik-dashboard
```

Execute this command

```
npm start
```

The terminal should be as follows:

<img src="https://github.com/CRCRR-CharITy13/IMS/assets/21689940/3fa1cf0d-7b90-4bef-90c5-0d97605f6c7c" width="512">

## 2.3. Connect to the landing page

Open a web browser, for example: Mozzila Firefox, Microsoft Edge, Google Chrome, etc. Go to the following address 

```
http://gik-ims.com:3000
``` 

You will be in the landing page of the application

<img src="https://github.com/CRCRR-CharITy13/IMS/assets/21689940/bb4fd2c8-6acb-45b5-80a1-2f0927e82a6b" width=512>

## 2.4. Access to the application and start testing

Use the given username and password to access to the application to start testing

# 3. API Testing (Backend Integration Testing)

