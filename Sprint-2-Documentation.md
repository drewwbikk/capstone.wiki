## Setup AWS Account

Navigate to [AWS](https://aws.amazon.com/) on a browser.

Choose Create an AWS Account.

In Root user email address, enter your email address, edit the AWS account name, and then choose Verify email address. An AWS verification email will be sent to this address with a verification code.

Following this, input your and your business's contact and billing information to complete account setup. 

When complete, you will be brought to a brand new AWS dashboard.

![AWS console](https://user-images.githubusercontent.com/70914096/165885780-5743e9f0-2f7c-4a35-843a-e8629d2735ba.png)

## Create Virtual Private Cloud (VPC), Internet Gateway (IGW), Subnet, and Route Table

Navigate to the VPC service, and then select VPC Dashboard on the side panel. Then, Launch VPC Wizasrd.

Select VPC with a Single Public Subnet. Use the following settings:

![image](https://user-images.githubusercontent.com/70914096/165886172-450d94cd-9678-42cf-9293-ee660334b018.png)

Then, create the VPC. This will also create a subnet, route table, and IGW automatically. 

### Deploy EC2 Instances

To deploy EC2 instances, navigate to the EC2 service. Then, select Launch instance.

Name the machine ad02. Select the Windows Server 2019 Base Amazon Machine Image (AMI). Then, select an instance type. For this project, we'll be using t2.micro for the free tier benefits. However, more compute power would be needed outside of this exercise. 

Create a new key pair for login, and use the .pem file format.

Use the following network settings:

![image](https://user-images.githubusercontent.com/70914096/165888179-c55079fe-46db-4a18-941b-bdae51a6f07e.png)

Configure the amount of storage needed. Again, for the exercise, only 30GB will be selected, but more is likely needed outside of this exercise.

Launch the instance.

![image](https://user-images.githubusercontent.com/70914096/165887001-ef5a7394-1988-47c7-b0fb-caeafdedfbb9.png)

The EC2 console should then look something like this:

![image](https://user-images.githubusercontent.com/70914096/165888217-c8755a26-907c-46e3-aff0-548e887e0898.png)

On the side panel, select Elastic IPs. We will need to Allocate an Elastic IP address and associate it with this instance. Select Allocate Elastic IP address, leave settings default, and click Allocate.

Then, select the new Elastic IP and click Assocaite Elastic IP address. Choose the ad02 instance.

Now, when you select the ad02 instance in the dashboard, it should show the elastic public IP. 

![image](https://user-images.githubusercontent.com/70914096/165888331-775383cc-9f81-465c-b390-7781d71583f1.png)

Now, connect to the instance by clicking Connect. Use the RDP client by downloading the RDP file. Then, use the key file created earlier to get the password. Open the RDP file and connect. 

![image](https://user-images.githubusercontent.com/70914096/165887392-9ea72888-70e5-45ec-81a6-3283b3123d6e.png)

You are now connected to the Windows Server machine that will be used for ADDS, DNS, and DHCP.

Optional: Change the Administrator password to be something more user-friendly. 

Open Server Manager and select Local Server. Change the Hostname and restart. There is no need to reconnect to the RDP for now.

![image](https://user-images.githubusercontent.com/70914096/165888852-6fc70413-f466-4c12-86f2-3512e23e3492.png)

Now, repeat these steps to launch the web server. Name it web02, select the RHEL-8 AMI, and use the following network settings:

![image](https://user-images.githubusercontent.com/70914096/165889196-f9e0379c-e5d4-40b2-9056-8367ca0fe42b.png)

Launch the instance. 

For now, create another Elastic IP address and associate it with the web02 instance. Then, connect to it using SSH and the keypair. 

![image](https://user-images.githubusercontent.com/70914096/165889484-a237f220-cfbb-418a-8898-21a30775ce8a.png)

### Create Site-to-Site VPN

