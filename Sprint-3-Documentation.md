## Create a DHCP options set in AWS VPC

This is necessary to broadcast domain and DNS information out to the instances on the VPC. 

Navigate to the VPC console -> DHCP option sets -> Create DHCP options set. Then, enter the Domain name, and the Domain name servers (make sure to enter ad02's IP as a backup DNS, since that will be set up soon).

![image](https://user-images.githubusercontent.com/70914096/166126524-e82952bd-2521-4080-b7a7-e4a3452c8897.png)

Then, associate this new DHCP options set with your VPC (under Actions).

Now, when the instances` DHCP addresses are renewed, they will obtain the new DNS and domain information, allowing them to access DNS. 

## Add ad02 to the domain. 

Launch server manager on ad02. Then, click on the Workgroup to enter the System Properties. Then, change the Computer name to ad02-yourname and add it as a member of yourname.local.

![image](https://user-images.githubusercontent.com/70914096/166127117-304abb24-71ec-4539-9639-e382dab29c5b.png)


