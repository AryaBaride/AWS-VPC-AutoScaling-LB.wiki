1) Go to EC2 Dashboard → Auto Scaling Groups.
2) Click Create Auto Scaling Group.
3) Name → Give a name for your ASG.
4) Launch Template → Create a new one:

![image](https://github.com/user-attachments/assets/4cf2bf7e-cce4-4893-bda5-35b56e5d9de9)

5) Choose Amazon Linux 2 AMI.
6) Instance Type → t2.micro.
7) VPC → Select the VPC created by you.

![image](https://github.com/user-attachments/assets/b18b1744-336c-4275-b263-0c323424bfa4)

8) Security Group → One allowing SSH (22) and HTTP (80).
9) Network → Select Private-Subnet-1 and Private-Subnet-2.

![image](https://github.com/user-attachments/assets/9b30a3b1-6984-41bc-bb55-fafa226d679e)

![image](https://github.com/user-attachments/assets/d813ee98-b25b-4dfa-8cdc-a7ecb81605b8)

10) Attach to Load Balancer → Select the load balancer created by you.

![image](https://github.com/user-attachments/assets/d9554871-0a79-48f6-bd1e-775545968f7c)

11) Desired Capacity → 2, Min → 1, Max → 3.
12) Click Create Auto Scaling Group.

![image](https://github.com/user-attachments/assets/fa6e1053-a9dc-4cdd-8f26-ca816f8d8095)


