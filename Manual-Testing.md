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

2.1. Get 


# 3. API Testing (Backend Integration Testing)

