A NAT Gateway allows private subnets to access the internet.

1) Create an Elastic IP

   ![image](https://github.com/user-attachments/assets/9ac55f23-74fb-4f3a-9b5b-f70dc4388c3d)

   Go to EC2 Dashboard → Elastic IPs.

   Click Allocate Elastic IP → Allocate.


2) Create a NAT Gateway

   ![image](https://github.com/user-attachments/assets/e756fc2c-d8e0-4dd6-ae3b-8351e0b8b049)

   Go to VPC Dashboard → NAT Gateways.

   Click Create NAT Gateway.

   Subnet → Select Public-Subnet-1.

   Elastic IP → Select the one you created.

   Click Create NAT Gateway.


3) Create a Route Table for Private Subnets

   ![image](https://github.com/user-attachments/assets/bf228015-fe83-416d-b425-76abc4ebf50d)

   Go to Route Tables.

   Click Create route table.

   Name → Private-RT.

   VPC → Select your VPC.

   Click Create route table.


4) Add NAT Gateway to Private Route Table
   
   ![image](https://github.com/user-attachments/assets/3babc0dc-1cef-4a0a-9141-1cf07adb1fbe)

   Select Private-RT, go to Routes tab.

   Click Edit routes → Add route: Destination → 0.0.0.0/0.

   Target → Select NAT Gateway created by you.

   Click Save.


5) Associate Private Subnets with Private Route Table
    
   ![image](https://github.com/user-attachments/assets/74ff5b49-3001-4928-8e10-f3642a9c26c0)

    Go to Subnet Associations in Private-RT.

    Select Private-Subnet-1 and Private-Subnet-2.

    Click Save.
