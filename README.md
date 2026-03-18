# Terraform AWS Nginx Lab

This project demonstrates how to provision an EC2 instance on AWS and automatically configure it using Terraform.

## What this project does

- Creates a Security Group allowing SSH (22) and HTTP (80)
- Launches an EC2 instance (Amazon Linux)
- Uses user_data to:
  - Install Nginx
  - Start and enable the service
  - Deploy a custom HTML page

## Technologies

- Terraform
- AWS EC2
- AWS Security Groups
- Linux (Amazon Linux 2023)
- Nginx

## How it works

Terraform provisions the infrastructure and executes a bootstrap script via user_data when the instance starts.

## Result

Nginx successfully deployed using Terraform user_data.

![Nginx Screenshot](images/nginx.png)

## Outputs

- Instance ID
- Public IP address

## Notes

This lab demonstrates infrastructure provisioning combined with basic configuration management using user_data.
