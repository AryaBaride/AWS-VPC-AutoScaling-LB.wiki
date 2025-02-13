Welcome to the AWS-VPC-AutoScaling-LB wiki!
This project sets up a highly available AWS infrastructure using a VPC with public and private subnets, an Application load balancer, and an Auto Scaling Group.

Pre-requisites: AWS Account

This setup includes:
1) AWS Virtual Private Cloud with Private and Public Subnets.
2) An Application Load Balancer
3) An Auto Scaling Group
4) NAT Gateway for private subnets
5) Internet Gateway (IGW) for public access 

![image](https://github.com/user-attachments/assets/b12aed15-3121-4b93-aedf-6c4f5a0f896a)
********
Project Description: 

**Virtual Private Cloud** helps you create an isolated space in the cloud environment. In this project we will be creating a VPC that consists of public and private subnets. Each availability zone will be having one private and public subnet in order to make the application highly available and reduce the latency issues. An **Internet gateway** will be attached to the public subnet in order to interact with the traffic outside the VPC. We will be configuring separate **route tables** for public and private subnets for controlling the traffic routing inside the VPC. A **NAT Gateway** will be configured in the public subnets to enable the servers in the private subnets interact with the network outside the VPC. An **Elastic IP** will be assigned to NAT Gateway in order to mask the IP addresses of the server in the private subnets while interacting outside the VPC. An **auto scaling group** will be configured to scale up/down the servers in the private subnets. An **Application Load Balancer** will equally distribute the traffic to the servers in private subnets.

