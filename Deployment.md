All websites, APIs and other applications are deployed on [Docker](https://www.docker.com/) using [Docker Compose](https://docs.docker.com/compose/) files.

All the docker compose files are found in the repository under the deployment folder.

Applications are deployed using [Nginx](https://www.nginx.com/) with [Reverse Proxies](https://en.wikipedia.org/wiki/Reverse_proxy#:~:text=In%20computer%20networks%2C%20a%20reverse,the%20reverse%20proxy%20server%20itself.) configured for each application.

## Deployment Setup

To start deploying an application, we need to have a `versions.env` file setup with environment variables of a version number package for each docker deployment applications.

Below is a layout of the versions.env file:

```
export TH3PL4GU3_VERSION=1.x
export PORTFOLIX_VERSION=1.x
.
.
.
```

## Deploying a New Application

To deploy a new application, we need to follow the steps below:

1. Add the version number of the Docker package in `versions.env`
2. Run the `versions.env` file for the version to get stored in the environment variable with the command `source versions.env`
3. Create a separate folder with the name of the application and navigate to it.
3. Create the docker-compose file according to the application's needs. When exposing the ports, make sure it is available and that
no other applications are using it.
4. If the file has a secret.env file needed, create it in its folder.
5. Finally, run the command `docker-compose up --build -d` to build and run the container in detached mode.

## Configuring Reverse Proxies on Nginx

Lorem ipsum

## Configuring Let's Encrypt SSL Certificate

Lorem ipsum

## Destroying an application

Lorem ipsum