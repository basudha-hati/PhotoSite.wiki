# What happens when an instance stops running?

When you stop an instance, the data on any instance store volumes is erased. 

Before you stop an instance, verify that you've copied any data that is needed from the instance store volumes to persistent storage, such as Amazon EBS or Amazon S3. This can be achieved by "freezing" the instance and saving it in Amazon S3 as an AMI and then reinstate or duplicate it. 

## Exporting an instance as a VM using VM Import/Export
### Prerequisites
* >  Install the AWS CLI
* >  Create an Amazon S3 bucket for storing the exported instances or choose an existing bucket. 
* >  Attach an access control list (ACL) to your S3 bucket with [grants](https://docs.aws.amazon.com/AmazonS3/latest/userguide/acl_overview.html). 
      
### Considerations for instance export
There are following limitations to exporting instance as a VM.
* > >  Must export your instances and volumes to one of the following image formats that is supported by  virtualization environment :

    * > >     Open Virtual Appliance (OVA), compatible with VMware vSphere versions 4, 5, and 6.

    * > >     Virtual Hard Disk (VHD), compatible with Citrix Xen and Microsoft Hyper-V virtualization products.

    * > >     Stream-optimized ESX Virtual Machine Disk (VMDK), compatible with VMware ESX and VMware vSphere versions 4, 5, and 6.

* > >  If an instance contains third-party software provided by AWS then it cannot be exported
* > >  If an instance has more than one virtual disk then it cannot be exported.
* > >  VMs with volumes larger than 1 TB are not supported.

### Start an instance export task

To export your instance, use the create-instance-export-task command. 

`aws ec2 create-instance-export-task --instance-id instance-id --target-environment vmware --export-to-s3-task file://C:\file.json`

The exported file is written to the specified S3 bucket in the following S3 key:

`prefixexport-i-xxxxxxxxxxxxx.format` (for example, photosite-bucket/vms/export-i-1234567890abcdef0.ova).

The file file.json is a JSON document that contains the required information.
 
{
     
    "ContainerFormat": "ova",

    "DiskImageFormat": "VMDK",

    "S3Bucket": "my-export-bucket",

     "S3Prefix": "vms/"
  }

### Monitor an instance export task

`aws ec2 describe-export-tasks --export-task-ids export-i-1234567890abcdef0`

### Cancel an instance export task

`aws ec2 cancel-export-task --export-task-id export-i-1234567890abcdef0`

### What are the cost involved?

There is a standard charge of [Amazon S3 rates](https://aws.amazon.com/s3/pricing/) for the bucket where the exported VM is stored when the instance is exported. In addition, there might be a small charge for the temporary use of an Amazon EBS snapshot. 

      
