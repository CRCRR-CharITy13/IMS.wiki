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

### Environment variables configuration for Go:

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

If the current value of `CGO_ENABLED` is 0, set it to 1 by typing the following command

```
set CGO_ENABLED=1
```

Run `go env` again, to check if `CGO_ENABLED=1`

### Launch the back-end part
```
go run main.go
```

### Install and Configure the C compiler

In case that it need to compile certain Go modules, for example: the GORM driver for SQLite, and the C compiler has not installed on the machine yet, the following error message would appear

```
C:\Users\CRCRR YP 3\working\IMS\gik-api>go run main.go
# runtime/cgo
cgo: C compiler "gcc" not found: exec: "gcc": executable file not found in %PATH%
```

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/e75f3400-f1ec-4671-82a2-02c0d63ff01f)


* Follow the steps in this documentation to install MinGW and add the compiler to the `PATH `system environment: 

https://www.linkedin.com/pulse/installing-gcc-compiler-windows-run-c-program-gitbash-david-michael/

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/16c02b29-b6b1-4a94-8eaf-bae1a2138f70)

### Open a command prompt and check if gcc is well installed

![image](https://github.com/CRCRR-CharITy13/IMS/assets/21689940/3acbaf36-3008-42d9-9dda-8f0bc49f0f6a)

### Launch the back-end part

```
go run main.go
``` 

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
