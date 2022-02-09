## Configure ad01

Configure manual networking using Powershell and `sconfig` (IP: 10.0.0.5, Gateway 10.0.0.2, DNS 10.0.0.2 (for now))

Run through all available Windows updates (in sconfig as well). 

### Configure ADDS on ad01

In this environment, ad01 is running Windows Server Core. This means that there is no GUI. While it may seem much more difficult without a GUI, PowerShell commands and command-lets are intuitive and it is easy to start configuring through PowerShell commands. 
* Configure Network Services using `sconfig` command
* Add ADDS (Active Directory Domain Services) role to ad01
```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```
* Install the Forest
```powershell
Install-ADDSForest -DomainName yourname.local
```

### Add Initial Users to Domain

You will want to add two users: `yourname` and `yourname-adm`. `yourname` will be the account you use normally on the domain, while `yourname-adm` will be the account that is a Domain Admin, and you will use that account's credentials when it is necessary to perform tasks that need administrator permissions. **Do not use your -adm account when you don't need to.** While staying logged on to your -adm account unnecessarily can be a security risk depending on how your environment is setup, the bigger risk is making accidental changes to the domain that either cannot be reversed, or will take an exorbitant amount of time to fix. The simple separation of your administrator privileges can help prevent issues like these.

* Create the User
```powershell
# Create the accounts
New-ADUser yourname
New-ADUser yourname-adm

# Set the passwords for the accounts
Set-ADAccountPassword -Identity yourname
Set-ADAccountPassword -Identity yourname-adm

# Enable the accounts (Note: You can only do this after setting the password)
Enable-ADAccount yourname
Enable-ADAccount yourname-adm

# Add the -adm account to the Domain Admins group
Add-ADGroupMember -Identity "Domain Admins" - Members yourname-adm
```


## Configure mgmt01

Configure manual networking using Powershell and `sconfig` (IP: 10.0.0.10, Gateway 10.0.0.2, DNS 10.0.0.5)

Run through all available windows updates. 

### Joining and managing the domain

Using `sconfig` again, join the domain and restart. Log in as the named domain admin. 

The local server page should look like the following when done:

![local server properties](https://user-images.githubusercontent.com/70914096/153122405-6bbba1b0-c49f-4bf3-8614-6eebb081bffb.png)

Add ad01 as a managed server through Manage -> Add servers. It should look like the following when done:

![managed servers](https://user-images.githubusercontent.com/70914096/153122441-4b57c4d6-95a6-412c-9f7c-f55f334286ac.png)

Using Manage -> Add Roles and Features, install remote management tools for AD DS and DNS.

![add adds and dns remote server administration tools](https://user-images.githubusercontent.com/70914096/153121985-30a08f40-1d26-4cc9-bcb8-a985f96ba5d8.png)

Then, go to Tools -> DNS. The DNS server is running on ad01. Create a reverse lookup zone, and then A and PTR records for all servers.

It should look like the following when complete: 

![forward zone](https://user-images.githubusercontent.com/70914096/153122756-77ff7213-6a9e-4213-9d47-6ff20fcb55da.png)

![reverse zone](https://user-images.githubusercontent.com/70914096/153122968-4f52ed97-9477-456a-bb30-7ed07aaf882c.png)

Now, install DHCP role for ad01 and remote management tools for mgmt01 using Manage -> Add Roles and Features. Complete DHCP configuration using the GUI. 

Open up the DHCP manager, and create a new DHCP scope, with IPs in the range of 10.0.0.50-10.0.0.100. It should look like this when complete: 

![dhcp scope](https://user-images.githubusercontent.com/70914096/153123769-0a2fab9c-569a-41d6-85b8-36f51e0c134c.png)

Test that this works by having wks01 get an IP using DHCP. 

![dhcp working on wks01](https://user-images.githubusercontent.com/70914096/153123900-acbe5d9a-67ed-4275-92cd-a76dfd291614.png)

## Join wks01 to Domain

Now, it's time to join wks01 to the domain. Do this through the Control Panel -> System and Security -> System -> Change Settings. Change the hostname and join the machine to the domain. It will prompt a restart. 

After restarting, you should be able to log in as your named domain user.

![complete domain join wks01](https://user-images.githubusercontent.com/70914096/153124679-f2e2a4fc-a0ae-4f55-a8d1-696acdc6823d.png)

## Configure fs01

Configure manual networking using Powershell and `sconfig` (IP: 10.0.0.20, Gateway 10.0.0.2, DNS 10.0.0.5)

Run through all available Windows updates (in sconfig as well). 

Using `sconfig` again, join the domain, set the hostname, and restart. Be sure you can log into fs01 with a named domain account.

Now, the rest will be done on mgmt01. Add fs01 as a managed server, just like how you did for ad01.

![fs01 server on mgmt01](https://user-images.githubusercontent.com/70914096/153128468-a83c0a56-2c57-460a-bb6e-e13281046e3e.png)