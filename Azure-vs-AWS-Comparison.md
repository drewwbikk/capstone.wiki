## Comparison

|                         	| AWS                                                                                                                               	| Azure                                                                                           	|
|-------------------------	|-----------------------------------------------------------------------------------------------------------------------------------	|-------------------------------------------------------------------------------------------------	|
| Availability Zones      	| 61                                                                                                                                	| 140                                                                                             	|
| Networking Services     	| <ul><li>IP/Elastic IP/ELB</li> <li>Virtual Private Cloud</li> <li>Route 53 (DNS)</li> <li>Firewall heavily configurable</li></ul> 	| <ul><li>Automatic IP assignment</li> <li>Load-balancing</li></ul>                               	|
| "Ecosystem" Features    	| AWS Software Marketplace                                                                                                          	| Limited Linux options and no marketplace                                                        	|
| Machine/Instance Access 	| Each AWS instance can be accessed separately                                                                                      	| Machines are grouped into single service and respond to the same domain name with various ports 	|
| Key Features            	| Zero setups, Detailed Monitoring, Auto-scaling                                                                                    	| High performance at a lower cost                                                                	|
| Security Features       	| IAM Defined roles with permission controls                                                                                        	| Permissions per account                                                                         	|

## Advantages of AWS

* Compute Cloud allows you to increase or decrease storage according to the need of your organization
* AWS enables you to select an operating system, programming language, database of your choice.
* Offers more data centers for availability and low latency
* Stronger analytics support
* Easy to follow documentation

## Advantages of Azure

* Fully scalable cloud computing platform offers open access across multiple languages, frameworks, and tools
* Support for legacy Microsoft software
* One-click migrations

## Disadvantages of AWS

* AWS elastic load balancer is not equipped to handle as many requests as it receives
* AWS lacks customer support, so it more suitable for a technically savvy group of consumers and those companies who have their own tech support team
* The number of choices offered by AWS is confusing to those who may not speak the language of technology.

## Disadvantages of Azure

* Customer service is not transparent, and data is hosted globally. So, if you have data restrictions where it must be stored in a specific country, at that time you need to verify/specify with Microsoft
* Less flexibility about non-Windows server platforms, when compared to AWS

## Conclusion

For a larger enterprise operation with an expansive infrastructure and dedicated IT team, Microsoft Azure is the hands-down choice with their hybrid cloud services they offer. While it is reported that they have good technical support, Amazon’s AWS is more flexible for the approach outlined in this project. With more expansive Linux options and better networking services, AWS is an overall better choice for the hybrid cloud approach I will be taking in this project: using individual services like EC2, and without employing these company’s services on-premise. 

On top of this, with Amazon’s easy-to-follow documentation, that will be helpful for, not only this implementation, but theoretical future implementations in real small/medium-sized businesses, where the IT team and/or knowledge may be limited. It is invaluable to have thorough documentation for specific issues with deployment or maintenance down the road. 