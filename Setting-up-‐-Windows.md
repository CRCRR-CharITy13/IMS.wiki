# 1. Install software and libraries

## 1.1. Install Git for Windows
https://git-scm.com/download/win

## 1.2. Install Visual Studio Code
https://code.visualstudio.com/

## 1.3. Install the Go programming language
https://go.dev/doc/install

## 1.4. Install Nodejs
https://nodejs.org/en/download/

# 2. Get the source code and configuration

## 2.1 Clone the code repository at Github

```
git clone https://github.com/CRCRR-CharITy13/IMS.git
```

## 2.2 Configure and Run the back-end part

### 2.2.1 Change to the back-end folder

* Move to the IMS/gik-api folder
* Change the corresponding HOST field in the IMS/gik-api/.env file
* Type "`cmd`" in the "_**search box**_" at the left-down corner of the window to launch the terminal prompt

<img src="https://github.com/CRCRR-CharITy13/IMS/assets/21689940/e0a0123e-420d-41e8-8bd8-5ddc9e4f0dba" width=256>

* Type the following command

```
cd working\IMS\gik-api
```

### 2.2.2 Install and Configure the C compiler

Download the Cywin installer (setup-x86-64.exe) from this page: https://www.cygwin.com/install.html

Launch the installer, keep the default step, and make sure to select `mingw64-x86_64gcc-core` to install

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/d5c8bf8d-b23b-4d5a-960b-f10717feed6d)

Type the keyword "`system environment variables`" in the Windows search bar, to open the System Properties dialog box which allows editing environment variables, then **add "C:\cywin64\bin to the `Path ` variables**

<img src="https://github.com/CRCRR-CharITy13/IMS/assets/21689940/7b6fe39c-171a-4679-a7f4-6ed2a49b7e7f" width=256>

### 2.2.3 Environment variables configuration for Go:

In the command prompt, type 

```
go env
```

It will display the list of environment variables as follows:

```C:\Users\CRCRR YP 3\working\IMS\gik-api>go env
set GO111MODULE=
set GOARCH=amd64
set GOBIN=
set GOCACHE=[depend on your computer]
set GOENV=[depend on your computer]
set GOEXE=.exe
set GOEXPERIMENT=
set GOFLAGS=
set GOHOSTARCH=amd64
set GOHOSTOS=windows
set GOINSECURE=
set GOMODCACHE=[depend on your computer]
set GONOPROXY=
set GONOSUMDB=
set GOOS=windows
set GOPATH= [depend on your computer]
set GOPRIVATE=
set GOPROXY=https://proxy.golang.org,direct
set GOROOT=[depend on your computer]
set GOSUMDB=sum.golang.org
set GOTMPDIR=
set GOTOOLCHAIN=auto
set GOTOOLDIR=[depend on your computer]
set GOVCS=
set GOVERSION=go1.21.4
set GCCGO=gccgo
set GOAMD64=v1
set AR=ar
set CC=gcc
set CXX=g++
set CGO_ENABLED=0
set GOMOD=[depend on your computer]
set GOWORK=[depend on your computer]
set CGO_CFLAGS=-O2 -g
set CGO_CPPFLAGS=
set CGO_CXXFLAGS=-O2 -g
set CGO_FFLAGS=-O2 -g
set CGO_LDFLAGS=-O2 -g
set PKG_CONFIG=pkg-config
set GOGCCFLAGS=-m64 -fno-caret-diagnostics -Qunused-arguments -Wl,--no-gc-sections -fmessage-length=0 -ffile-prefix-map=C:\Users\CRCRRY~1\AppData\Local\Temp\go-build2307931162=/tmp/go-build -gno-record-gcc-switches
```

If the current value of and `CC` is `gcc`, and `CGO_ENABLED` is 0, set them _**permanently **_to 1 and `x86_64-w64-mingw32-gcc`, respectively by typing the following commands

```
go env -w CC=x86_64-w64-mingw32-gcc
go env -w CGO_ENABLED=1
```

Run `go env` again, to check if `CC=x86_64-w64-mingw32-gcc` and `CGO_ENABLED=1`

### 2.2.4 Launch the back-end part

```
go run main.go
``` 

*Note: at the first time, the initialization time would be quite long as it needs to download the packages

The command prompt should be as follows:

<img src="https://github.com/CRCRR-CharITy13/IMS/assets/21689940/18d2ea9a-335a-4e91-9009-bf65c38df9c9" width=512>


## 2.3. Configure and Run the front-end part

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

<img src="https://github.com/CRCRR-CharITy13/IMS/assets/21689940/3fa1cf0d-7b90-4bef-90c5-0d97605f6c7c" width=512>

# 3. Setup hostname and launch an application

## 3.1 Configure the hostname

Launch Notepad as an administrator, then open: C:\Windows\systems32\drivers\etc\hosts, (it is a hidden file, type directly the absolute path above to open it with Notepad, under the administrator permission). Add the following line to the end of the file 

<img src="https://github.com/CRCRR-CharITy13/IMS/assets/21689940/909cf586-d669-41c3-b4c0-f9ae6bcac2a4" width=512>

## 3.2 Open the landing page

Open a web browser, connecting to the front-end by the following address:

```
http://gik-ims.com:3000
```
You will be in the landing page of the application

<img src="https://github.com/CRCRR-CharITy13/IMS/assets/21689940/bb4fd2c8-6acb-45b5-80a1-2f0927e82a6b" width=512>
