Provisioning of Prometheus and Helios (the sandbox version of Prometheus) is done using [Terraform](https://www.terraform.io/).

## Provisioning Setup

To create a droplet, we need to add 2 variable files (dev and prod) in terraform named `dev_vars.tfvars` and `prod_vars.tfvars` respectively.

Below is a template of the file:

```
/*** 
**** Digital Ocean Settings
***/
do_settings_token="" #To replace with a token


/*** 
**** Droplet Specs 
***/
dev_droplet_name = "" #To replace with droplet name
dev_droplet_location = "nyc3"
dev_droplet_size = "s-1vcpu-1gb" #Change to droplet's needs
dev_droplet_image = "docker-20-04"


/*** 
**** Droplet Connection
***/
dev_droplet_connection_location= "" #Path to ssh key


/*** 
**** Droplet Setup
***/
dev_droplet_setup_comms = [
      "export PATH=$PATH:/usr/bin", # Set Path env
      "apt-get update -y", # Run an update
      "apt-get -y install nginx git", # Install nginx, git
      "ufw disable", # Disable Firewall
      "mkdir -p /home/th3pl4gu3/deployements", # Create working directory
      "apt-get update -y && apt-get upgrade -y", # Run full update and upgrade
    ]
```
After all necessary files has been added, we run `terraform init` to initialize necessary terraform files.

## Creating a Droplet in Production

To create a droplet in production, we need to specify the production variables `prod_vars.tfvars`.

The **production** variables will build the Prometheus Droplet used in production.

To create the instance, we navigate to the `provisioning` folder and run `terraform apply -var-file=prod_vars.tfvars`


## Creating a Droplet in Development

To create a droplet in development, we need to specify the development variables `dev_vars.tfvars`.

The **development** variables will build the Helios Droplet used in sandboxing.

To create the instance, we navigate to the `provisioning` folder and run `terraform apply -var-file=dev_vars.tfvars`


## Destroying a Droplet in Production

To destroy a Droplet, we need to specify which environment (dev or prod) to destroy.

To destroy the instance, we navigate to the `provisioning` folder and run `terraform destroy -var-file=VAR_FILE`