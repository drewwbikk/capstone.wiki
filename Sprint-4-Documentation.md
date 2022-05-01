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

### Create new subnet (optional)

Navigate to the AWS VPC console and create a new subnet; call it fsx-subnet. Use tge CIDR block 192.168.1.0/24.

Select an availability zone that is compatible with FSx (us-east-1a and us-east-1b both work).

![image](https://user-images.githubusercontent.com/70914096/166160904-9fd28b61-254a-4753-b23a-036515b29618.png)

Next, we'll have to update the VPN settings to include this subnet. On ad02, navigate to the OpenVPN Access Server Admin UI (https://vpn02-yourname:943/admin). Then, add 192.168.1.0/24 as a private subnet accessible to VPN clients.

![image](https://user-images.githubusercontent.com/70914096/166135469-0ef3cced-9eb6-4f8f-8b64-c60798d7daf4.png)

Save your settings and reload the server. Then, restart the client machine on premise. 

On premise, navigate to fw01's UI config. Add a static route for the 192.168.1.0/24 subnet to go through the VPN gateway. 

![image](https://user-images.githubusercontent.com/70914096/166160986-de66a12a-2267-413a-b770-ddb5e0072a36.png)

Next, you'll need to create a subnet in AD Sites and Services for the new subnet. Associate it with the AWS site. 

![image](https://user-images.githubusercontent.com/70914096/166161027-1f53dc31-d6d5-4ab0-8153-fe93dd4a1b49.png)

Finally, create a reverse lookup zone for the new subnet. Be sure this is replicated across both domain controllers before moving forward with creating the FSx server.

![image](https://user-images.githubusercontent.com/70914096/166161063-689cbcfb-8f52-45b4-b23a-b2235c9c3ff1.png)

### Validate AD Config

To ensure that you are meeting all requirements, follow the guide [here](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/validate-ad-config.html#test-ad-network-config). You should see a successful test result at the end. 

### Setup

Visit AWS's [page for FSx](https://aws.amazon.com/fsx/windows/) and click Get Started. It will bring you to the console. Then, click Create file system.

You'll want to choose FSx for Windows File Server. For the purposes of this project, Single-AZ deployment was selected. However, for higher availability, Multi-AZ should be used.

![image](https://user-images.githubusercontent.com/70914096/166135457-6369aaa2-df1a-42ad-abc0-c5b0ac17c6d2.png)

If your subnet in AWS is in a compatible availability zone, then select that VPC and subnet. Otherwise, create a new subnet inside your VPC using a compatible availability zone (us-east-1a and us-east-1b are both compatible). See steps for doing that [here](#create-new-subnet).

Input all of your domain information, using the service account and OU created earlier. 

![image](https://user-images.githubusercontent.com/70914096/166135490-e268532d-0db1-447b-b4de-ea678260e00e.png)

Optionally, expand the Access section, and come up with a custom DNS name you want to associate with the file system.

![image](https://user-images.githubusercontent.com/70914096/166135518-06761286-1f01-412e-a442-207a9d1c6d45.png)

Click Next and then Create file system. This will take several minutes.

Once setup is completed, you should be able to access the new file server `\\fsx-dns-name.yourname.local`. It should have a default share of `share`.

![image](https://user-images.githubusercontent.com/70914096/166161355-c747cc12-de97-42b1-8b72-2b3ae3de149f.png)

You can add this share as a new mapped drive (I chose X) to the GPO for mounted file shares from Sprint 1. See instructions [here](
https://github.com/drewwbikk/capstone/wiki/Sprint-1-Documentation#mounting-the-file-share-using-ad).

![image](https://user-images.githubusercontent.com/70914096/166161773-4bd030f6-cf8a-4fb5-8fd2-48b3b4fdb0f9.png)
