# Install software and libraries

## Install Git for Windows
https://git-scm.com/download/win

## Install Visual Studio Code
https://code.visualstudio.com/

## Install the Go programming language
https://go.dev/doc/install

## Install Nodejs
https://nodejs.org/en/download/

# Get the source code and configuration

## Clone the code repository at Github

## Configure and Run the back-end part

### Change to the back-end folder

* Move to the IMS/gik-api folder
* Change the corresponding HOST field in the IMS/gik-api/.env file
* Type "`cmd`" in the "_**search box**_" at the left-down corner of the window to launch the terminal prompt

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/e0a0123e-420d-41e8-8bd8-5ddc9e4f0dba)


* Do the following commands

```
cd working\IMS\gik-api
```
### Launch the back-end part
```
go run main.go
```

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/e75f3400-f1ec-4671-82a2-02c0d63ff01f)

*Note: at the first time, the initialization time would be quite long as it needs to download the packages

## Configure and Run the front-end part

Open another command prompt, type the following commands

```
cd working\IMS\gik-dashboard
npm install --force
npm audit fix --force
```
After installing all packages, type
```
npm start
```

The terminal should be as follows:

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/3fa1cf0d-7b90-4bef-90c5-0d97605f6c7c)
