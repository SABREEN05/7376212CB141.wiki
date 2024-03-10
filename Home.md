Welcome to the 7376212CB141 wiki!


# Installation of VS Code
             Download Visual Studio Code from -----> https://code.visualstudio.com/ and install the vs code executable file
# Installation of Golang
             Download Go lang for windows from -------> https://go.dev/dl/ and install the go lang executable file
# Installation of Go extension
             Install Go extension in VS Code from Visual Studio Code
# Installation of Postman
             Download postman for windows from --------> https://www.postman.com/downloads/ 
             Install the postman executable file and then sign in with 
             in the  Gmail account. 
# Installation of Docker
             Download docker for windows from ------> https://www.docker.com/products/docker-desktop/

Create a folder in your desktop and open it in your VS code
Write your first code in Golang and save the file.
Open new terminal and type (go run your file name) in the command prompt

![Screenshot 2024-03-10 114557](https://github.com/SABREEN05/7376212CB141/assets/131236282/fc789701-ae97-4c20-8894-23cc31c99312)

# Create build stage based on buster image
FROM golang:1.16-buster AS builder
# Create working directory under /app
WORKDIR /app
# Copy over all go config (go.mod, go.sum etc.)
COPY go.* ./
# Install any required modules
RUN go mod download
# Copy over Go source code
COPY *.go ./
# Run the Go build and output binary under hello_go_http
RUN go build -o /hello_go_http
# Make sure to expose the port the HTTP server is using
EXPOSE 8080
# Run the app binary when we run the container
ENTRYPOINT ["/he
ENTRYPOINT ["/hello_go_http"]

docker images

cd .\http-server\

docker build -t 7376212cb141 .

