# FSx for Windows File Server

## Prerequisites

You will need to set up a service account for FSx to use. In Active Directory Users and Computers, create a new user in the Managed Service Accounts folder. Name is fsx. Now, create a new OU called fsx. Right-click the OU and choose Delegate Control.

Add the fsx user.

![image](https://user-images.githubusercontent.com/70914096/166134939-acdb83b8-82fa-4215-aa36-b0d8ad8d867c.png)

Then, choose Create a custom task to delegate. Then, select Only the following objects in the folder, and select Computer objects. Also select both Create selected objects in this folder and Delete selected objects in this folder.

![image](https://user-images.githubusercontent.com/70914096/166135033-6a0070bd-b526-4614-bad4-fbee08f7946d.png)

For permissions, choose the following (these can all be found in the General permissions):

* Reset Password
* Read and write Account Restrictions
* Validated write to DNS host name
* Validated write to service principal name

Then, finish the wizard.

Use the same wizard on the Computers folder. Add the fsx user.

Choose Create a custom task to delegate. Then, select Only the following objects in the folder, and select Computer objects. Also select Create selected objects in this folder. 

Then, add the following permission (this can be found under Creation/deletion of specific child objects):

* Create All Child Objects

![image](https://user-images.githubusercontent.com/70914096/166135383-c178fd5c-0452-47cc-b3a4-7e6ba9acca38.png)

Then, finish the wizard.

### Setup

Visit AWS's [page for FSx](https://aws.amazon.com/fsx/windows/) and click Get Started. It will bring you to the console. Then, click Create file system.

You'll want to choose FSx for Windows File Server. For the purposes of this project, Single-AZ deployment was selected. However, for higher availability, Multi-AZ should be used.

![image](https://user-images.githubusercontent.com/70914096/166135457-6369aaa2-df1a-42ad-abc0-c5b0ac17c6d2.png)

If your subnet in AWS is in a compatible availability zone, then select that VPC and subnet. Otherwise, create a new subnet inside your VPC using a compatible availability zone (us-east-1a and us-east-1b are both compatible). If you do this, use a 192.168.1.0/24 CIDR block. You'll also have to update the OpenVPN Access Server settings to allow access to this new subnet from the 10.0.0.0/24 client. If you need to do this, you will need to edit the VPN settings BEFORE moving forward, as the subnet will need to be accessible for the domain join. 

![image](https://user-images.githubusercontent.com/70914096/166135469-0ef3cced-9eb6-4f8f-8b64-c60798d7daf4.png)

Input all of your domain information, using the service account and OU created earlier. 

![image](https://user-images.githubusercontent.com/70914096/166135490-e268532d-0db1-447b-b4de-ea678260e00e.png)

Optionally, expand the Access section, and come up with a custom DNS name you want to associate with the file system.

![image](https://user-images.githubusercontent.com/70914096/166135518-06761286-1f01-412e-a442-207a9d1c6d45.png)

Click Next and then Create file system. This will take several minutes.

