# General Roadmap
More details can be found in this pdf document:

https://drive.google.com/file/d/1O7BPt3ikyjyAIIMAX8D9LmMTRKJUCGeU/view?usp=sharing

(Many thanks to Le Minh Dung (https://www.linkedin.com/in/le-minh-dung-61005921/) for his mentorship on AWS deployment)

# Deployment on an AWS EC2

Login the instance with the private key

## 1. Install git

```
sudo yum update -y
sudo yum install -y git
```

## 2. Install Golang

```sudo yum update -y```

```sudo yum install -y golang```

## 3. Run the backend. 

In case there is the conflict between the versions of the packages, it can be solved by deleting the current `go.mod` and `go.sum` and update the requirements again by:

```
go mod init GIK_Web
go mod tidy
```
and run

```go run main.go```

## 4. Install node.js

Follow the instructions at:

https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/setting-up-node-on-ec2-instance.html

## 5. Install dependency of the front-end module

```npm install```

## 6. Install Docker

Follow the instructions at:

https://docs.aws.amazon.com/AmazonECS/latest/developerguide/create-container-image.html