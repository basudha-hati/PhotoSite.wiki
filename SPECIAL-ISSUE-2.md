# What happens when you reboot an instance and what can be done?

An instance reboot is equivalent to an operating system reboot. In most cases, it takes only a few minutes to reboot your instance. When you reboot an instance, it keeps its public DNS name (IPv4), private IPv4 address, IPv6 address (if applicable), and any data on its instance store volumes. 

Rebooting an instance changes the public IP address. A public IP address is an IPv4 address that's reachable from the Internet. You can use public addresses for communication between your instances and the Internet. A public IP address is assigned to your instance from Amazon's pool of public IPv4 addresses, and is not associated with your AWS account. When a public IP address is disassociated from your instance, it is released back into the public IPv4 address pool, and you cannot reuse it. You cannot manually associate or disassociate a public IP address from your instance.

Using an **Elastic IP address** creates a persistent public IP address that can be associated to and from instances as you require. 

If you use dynamic DNS to map an existing DNS name to a new instance's public IP address, it might take up to 24 hours for the IP address to propagate through the Internet. As a result, new instances might not receive traffic while terminated instances continue to receive requests. To solve this problem also we can Elastic IP address.

## Elastic IP address

An Elastic IP address is a static IPv4 address designed for dynamic cloud computing. It is a public IPv4 address, which is reachable from the internet. If your instance does not have a public IPv4 address, you can associate an Elastic IP address with your instance to enable communication with the internet. For example, this allows you to connect to your instance from your local computer.

It is allocated to an AWS account, and is associated with it until it is released. By using an Elastic IP address, the failure of an instance or software can be masked  by rapidly remapping the address to another instance in your account. Alternatively, the Elastic IP address can be specified in a DNS record for your domain, so that your domain points to your instance.

## Working with Elastic IP addresses
Following mentioned tasks can be performed with Elastic addresses :

* > > Allocate an Elastic IP address

* > > Describe your Elastic IP addresses

* > > Tag an Elastic IP address

* > > Associate an Elastic IP address with an instance or network interface

* > > Disassociate an Elastic IP address

* > > Release an Elastic IP address

* > > Recover an Elastic IP address

[More Information on Elastic IP address](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html)


## Elastic IP address limit

By default, all AWS accounts are limited to five (5) Elastic IP addresses per Region, because public (IPv4) internet addresses are a scarce public resource. It is  strongly encouraged to use an Elastic IP address primarily for the ability to remap the address to another instance in the case of instance failure, and to use DNS hostnames for all other inter-node communication.

### To verify your current account limit for Elastic IP addresses

You can verify your limit in either the Amazon EC2 console or the Service Quotas console. Do one of the following:

* > >Open the Amazon EC2 console at https://console.aws.amazon.com/ec2/.

     Choose Limits from the navigation pane, and then enter IP in the search field. The limit is EC2-VPC Elastic IPs. If you have access to EC2- Classic, there is an additional limit, EC2-Classic Elastic IPs.

* > >Open the Service Quotas console at https://console.aws.amazon.com/servicequotas/.

     On the Dashboard, choose Amazon Elastic Compute Cloud (Amazon EC2). If Amazon Elastic Compute Cloud (Amazon EC2) is not listed on the Dashboard, choose AWS services, enter EC2 in the search field, and then choose Amazon Elastic Compute Cloud (Amazon EC2).

 On the Amazon EC2 service quotas page, enter IP in the search field. The limit is EC2-VPC Elastic IPs. If you have access to EC2-Classic, there is an additional limit, EC2-Classic Elastic IPs. For more information, choose the limit.

If you think your architecture warrants additional Elastic IP addresses, you can request a quota increase directly from the Service Quotas console.





## What are the fees incurred ?

A small hourly charge is imposed if an Elastic IP address is not associated with a running instance to ensure the efficient use of it. Even if it is associated with a stopped instance or an unattached network interface, a small amount is charged.

While your instance is running, you are not charged for one Elastic IP address associated with the instance, but you are charged for any additional Elastic IP addresses associated with the instance.
[On-Demand AWS Pricing](https://aws.amazon.com/ec2/pricing/on-demand/)


