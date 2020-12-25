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

To configure a reverse proxy for a new application, proceed with the steps below:

1. Create a folder for the application's logs using its name as the folder name in the directory `/var/log/nginx/your_app_name`
2. Navigate to `/etc/nginx/sites-available` on Prometheus
3. Create a new file for the application using the domain name as its file name i.e `www.domain.com`
4. Add the following configurations in the file:

```
server {
  listen        80;
  server_name   www.domain.com;

  location / {
    access_log  /var/log/nginx/your_app_name/access_your_app_name.log;
    error_log  /var/log/nginx/your_app_name/error_your_app_name.log;
    proxy_pass  http://localhost:8080;
  }
}
```
Here we are using `www.domain.com` and port `8080` as an example but use the given port and domain name for the application.

5. Navigate to /etc/nginx/sites-enabled
6. Enter command `ln -s ../sites-available/www.domain.com .`
7. Verify the validity of the nginx configuration with `nginx -t`
8. If the configuration is valid, run the command `service nginx restart` to restart the service.
9. The application should now be available at http://www.domain.com

## Configuring Let's Encrypt SSL Certificate

To create an SSL certificate for the application, we use Let's Encrypt. To bind it to the application, proceed with the following steps:

1. Run the command `certbot --nginx -d www.domain.com`. This runs certbot with the --nginx plugin, using -d to specify the domain names we’d like the certificate to be valid for. If that’s successful, certbot will ask how you’d like to configure your HTTPS settings. **Use redirect to HTTPS when asked.**

2. Certificates will be downloaded and configured on the correct Nginx configuration with SSL. The application will then be avialable on https://www.domain.com

## Verifying Certbot Auto-Renewal

Let’s Encrypt’s certificates are only valid for ninety days. This is to encourage users to automate their certificate renewal process. The certbot package we installed takes care of this for us by adding a systemd timer that will run twice a day and automatically renew any certificate that’s within thirty days of expiration. 

You can query the status of the timer with systemctl as such `systemctl status certbot.timer` and the output will be:

```
● certbot.timer - Run certbot twice daily
     Loaded: loaded (/lib/systemd/system/certbot.timer; enabled; vendor preset: enabled)
     Active: active (waiting) since Mon 2020-05-04 20:04:36 UTC; 2 weeks 1 days ago
    Trigger: Thu 2020-05-21 05:22:32 UTC; 9h left
   Triggers: ● certbot.service
```

To test the renewal process, you can do a dry run with certbot as such `certbot renew --dry-run`
 
If you see no errors, you’re all set. When necessary, Certbot will renew your certificates and reload Nginx to pick up the changes. If the automated renewal process ever fails, Let’s Encrypt will send a message to the email you specified, warning you when your certificate is about to expire.

## Updating an Application

To update an application, follow the steps below:

1. Update the version of the docker package of the application in `versions.env`
2. Make changes to the docker compose file if needed
3. Run the command `docker-compose up --build -d` and docker will rebuild the application with zero downtime.

## Destroying an Application

To stop a docker container of an application, go to the application's folder and run the command `docker-compose down`. The container will stop and remove unused resources linked to it.