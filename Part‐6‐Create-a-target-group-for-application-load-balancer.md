A Target Group is required to route traffic from the Application Load Balancer (ALB) to the EC2 instances in your Auto Scaling Group. 

1) Configure the Target Group

   Go to EC2 Dashboard.

   On the left panel, scroll down to Target Groups (under "Load Balancing").

   Click Create target group.

   Target Group Name → Enter a meaningful name.

   Target Type → Choose Instance (for EC2 instances).

   ![image](https://github.com/user-attachments/assets/b62c33e4-5a26-47d4-a0f9-c0481ca0d46b)

   Protocol → Choose HTTP.

   Port → Enter 80 (or 443 for HTTPS).

   VPC → Select the same VPC where your EC2 instances are running.

   Click Next.

   ![image](https://github.com/user-attachments/assets/71c8458f-c834-4439-b210-5af4a994616c)


2) Register Targets (EC2 Instances)

   Under Register targets, select the instances to attach.

   If using an Auto Scaling Group, the instances will be automatically added later.

   Click Include as pending below.

   ![image](https://github.com/user-attachments/assets/94eb9d5d-2c89-4836-b8db-77abf91e2978)

   Click Create target group.
   
   ![image](https://github.com/user-attachments/assets/4cad93fa-e558-4bee-9239-225f19a399bb)


3) Attach the Target Group to the Load Balancer

   Go to Load Balancers under EC2.

   Select your Application Load Balancer.

   Click on the Listeners tab.

   ![image](https://github.com/user-attachments/assets/003b299d-aa29-4e27-8afc-1f8dd23f9151)

   Under Rules, find the default rule and click View/edit rules.

   Click Edit and then Add action → Forward to....

   Select your Target Group.

   Click Save.