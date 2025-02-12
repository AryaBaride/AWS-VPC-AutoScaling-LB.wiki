Pre-requisites: AWS Account

Project Description: 
Virtual Private Cloud helps you create an isolated space in the cloud environment. In this project we will be creating a VPC that consists of public and private subnets. Each availability zone will be having one private and public subnet in order to increase the availability of the application and reduce the latency issues. An Internet gateway will be attached to the public subnet in order to interact with the traffic outside the VPC. We will be configuring separate route tables for public and private subnets for controlling the traffic routing inside the VPC. A NAT Gateway will be configured in the public subnets to enable the servers in the private subnets interact with the network outside the VPC. An Elastic IP will be assigned to NAT Gateway in order to mask the IP addresses of the server in the private subnets while interacting outside the VPC. An auto scaling group will be configured to scale up/down the servers in the private subnets. An Application Load Balancer will equally distribute the traffic to the servers in private subnets.


