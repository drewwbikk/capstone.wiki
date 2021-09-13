![mindmup](https://user-images.githubusercontent.com/70914096/133122531-3830a437-3cfa-493f-8c65-abde47f27b3f.png)

[Link to MindMup](https://app.mindmup.com/map/_free/2021/09/57b397f014b011ec9aa03f5e10788733)

## Notes

### On-Premise

Incl. all infrastructure necessary for business operation

### Domain Controller

- Win Server
- DFS controller as well?

### DNS

primary dns, alt on-cloud

### ADDS

primary dc, alt on-cloud

### DHCP

primary server, secondary on-cloud

### Web Server

redundant with on-cloud

### Router

will need VPC/VPN
pfSense or VYOS?

### On-Cloud

Incl. redundancies of core infrastructure

### Provider

Choose which cloud provider to use...Amazon AWS or Microsoft Azure?

### Cost

Research project to find costs of selected provider?

### AWS

Using t2 EC2 instances (with Elastic IPs?)

### Azure

Research project? to learn how to use and which services to use

### Domain Controller

- Win Server
- DFS controller as well?

### DNS

secondary dns, primary on-prem

### ADDS

secondary dc, primary on-prem

### DHCP

secondary server, primary on prem

### Web Server

Redundant with on-prem

### DFS

Implementing redundant on-prem and cloud DFS may be difficult. 
Consider incremental backups or something similar. 
Potential research project?

### VPC

Virtual Private Cloud incl. on-prem and on-cloud to create one virtual network
