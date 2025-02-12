1) Go to EC2 Dashboard → Auto Scaling Groups.
2) Click Create Auto Scaling Group.
3) Name → MyASG.
4) Launch Template → Create a new one:
5) Choose Amazon Linux 2 AMI.
6) Instance Type → t2.micro.
7) VPC → MyVPC.
8) Security Group → One allowing SSH (22) and HTTP (80).
9) Network → Select Private-Subnet-1 and Private-Subnet-2.
10) Attach to Load Balancer → Select MyALB.
11) Desired Capacity → 2, Min → 1, Max → 3.
12) Click Create Auto Scaling Group.
