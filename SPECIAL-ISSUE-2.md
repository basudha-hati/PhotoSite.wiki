# What happens when you reboot an instance and what can be done?

An instance reboot is equivalent to an operating system reboot. In most cases, it takes only a few minutes to reboot your instance. When you reboot an instance, it keeps its public DNS name (IPv4), private IPv4 address, IPv6 address (if applicable), and any data on its instance store volumes. 

Rebooting an instance changes the public IP address. A public IP address is an IPv4 address that's reachable from the Internet. You can use public addresses for communication between your instances and the Internet. A public IP address is assigned to your instance from Amazon's pool of public IPv4 addresses, and is not associated with your AWS account. When a public IP address is disassociated from your instance, it is released back into the public IPv4 address pool, and you cannot reuse it. You cannot manually associate or disassociate a public IP address from your instance.

Using an **Elastic IP address** creates a persistent public IP address that can be associated to and from instances as you require. 

If you use dynamic DNS to map an existing DNS name to a new instance's public IP address, it might take up to 24 hours for the IP address to propagate through the Internet. As a result, new instances might not receive traffic while terminated instances continue to receive requests. To solve this problem also we can Elastic IP address.

## Elastic IP address

An Elastic IP address is a static IPv4 address designed for dynamic cloud computing. It is a public IPv4 address, which is reachable from the internet. If your instance does not have a public IPv4 address, you can associate an Elastic IP address with your instance to enable communication with the internet. For example, this allows you to connect to your instance from your local computer.

It is allocated to an AWS account, and is associated with it until it is released. By using an Elastic IP address, the failure of an instance or software can be masked  by rapidly remapping the address to another instance in your account. Alternatively, the Elastic IP address can be specified in a DNS record for your domain, so that your domain points to your instance.

## Working with Elastic IP addresses

### Allocate an Elastic IP address

### Describe your Elastic IP addresses

### Tag an Elastic IP address

### Associate an Elastic IP address with an instance or network interface

### Disassociate an Elastic IP address

### Release an Elastic IP address

### Recover an Elastic IP address

### Elastic IP address limit





## what are the fees incurred ?

A small hourly charge is imposed if an Elastic IP address is not associated with a running instance to ensure the efficient use of it. Even if it is associated with a stopped instance or an unattached network interface, a small amount is charged.

While your instance is running, you are not charged for one Elastic IP address associated with the instance, but you are charged for any additional Elastic IP addresses associated with the instance.
[On-Demand AWS Pricing](https://aws.amazon.com/ec2/pricing/on-demand/)


