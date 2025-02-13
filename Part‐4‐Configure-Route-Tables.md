A route table controls traffic routing inside a VPC.

1) Create a Route Table for Public Subnets
   ![image](https://github.com/user-attachments/assets/5cb6904f-079a-4014-99fe-933efe451645)

   Go to Route Tables in VPC Dashboard.

   Click Create route table.

   Name → Public-RT.

   VPC → Select your VPC.

   Click Create route table.

*******

2) Add Internet Gateway to Public Route Table
   ![image](https://github.com/user-attachments/assets/b555eff5-6196-472b-88be-aeadd0fc4af4)

   Select Public-RT, go to the Routes tab.

   Click Edit routes → Add route: Destination → 0.0.0.0/0 (all traffic).

   Target → Select your Internet Gateway.

   Click Save changes.


*******

3) Associate Public Subnets with Public Route Table
   ![image](https://github.com/user-attachments/assets/47c686fb-f0a7-43cc-a19d-ec8944dade40)

   Go to the Subnet Associations tab in Public-RT.

   Click Edit subnet associations.

   Select Public-Subnet-1 and Public-Subnet-2.

   Click Save.