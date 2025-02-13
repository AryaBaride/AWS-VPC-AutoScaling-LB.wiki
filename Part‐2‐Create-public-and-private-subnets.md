Each Availability Zone will have one public and one private subnet. The IP addresses assigned to the VPC while creation will be equally divided into these private and public subnets.

In the VPC Dashboard, click Subnets on the left menu.
Click Create Subnet.

1) Create a Public Subnet in AZ1

   VPC → Select the VPC you created.

   Subnet name → Public-Subnet-1.

   Availability Zone → Choose one availability zone.

   IPv4 CIDR block → Enter 10.0.1.0/24 (256 IPs).

   Click Create subnet.
![image](https://github.com/user-attachments/assets/8870daed-0261-41f8-a737-28e010cf09ff)

2) Create a Private Subnet in AZ1

   Subnet name → Private-Subnet-1.

   Availability Zone → Same as the previous subnet.

   IPv4 CIDR block → 10.0.2.0/24.

   Click Create subnet.
![image](https://github.com/user-attachments/assets/e110879e-0836-4caf-a75d-7d45e0bc0f00)

3) Create a Public Subnet in AZ2

   AZ: Choose another availability zone, CIDR: 10.0.3.0/24.
![image](https://github.com/user-attachments/assets/df267d58-0cd9-4479-9a4e-8d6b4132214b)

4) Create a Private Subnet in AZ2

   AZ: Same as the previous subnet, CIDR: 10.0.4.0/24
![image](https://github.com/user-attachments/assets/c582a2de-1222-49e3-93cb-dae6c02eaa1f)
