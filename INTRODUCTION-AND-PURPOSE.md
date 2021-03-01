## PHOTOSITE in Ruby on rails deployed on AWS EC2

The purpose of this project is to create a photo-sharing site in Ruby on rails. This website has users, photos, and comments related to each user implemented with the data that is pre-entered into SQL-Lite database with photos stored in AWS S3 bucket. As of now, for the implementation of this project, data is manually entered into the database by the administrator. 


### Our project has the following two URLs:

* > The first URL is `/users/index` 
When our application hits this URL it returns the list of all users present in the database. The user name is a link which on clicking displays the photos and comments for that user. 



* > The second URL is `/photos/index/id`
When a user clicks on the user's first name link in the above-mentioned URL, then it gets directed to this URL which gets the photos for that respective user. `User` gets identified with the attribute `id` which is passed as a parameter to the URL.  


This project is implemented using the following :
* Ruby on rails
* SQL-lite DB
* AWS S3
* Docker
* AWS EC2


### URL to Youtube Video

## How to create a Docker Container

### Docker set up in the local machine
* Launched **Docker** from terminal 
* Change path to the directory where code for Photosite application on rails is stored
* Create Dockerfile as shown below:
		

		FROM ruby:3.0.0-preview2-buster
		
		# throw errors if Gemfile has been modified since Gemfile.lock
		# RUN bundle config --global frozen 1
		
		RUN mkdir -p /usr/src/app
		WORKDIR /usr/src/app
		
		EXPOSE 3000
		CMD ["rails", "server", "-b", "0.0.0.0"]
		
		RUN apt-get update && apt-get install -y nodejs --no-install-recommends && rm -rf /var/lib/apt/lists/*
		
		COPY Gemfile /usr/src/app/
		
		# Uncomment the line below if Gemfile.lock is maintained outside of build process
		# COPY Gemfile.lock /usr/src/app/
		
		
		RUN bundle install
		
		COPY . /usr/src/app
		

* After creating the Dockerfile on the same path where the code for Rails application is lying, created the docker image using the below command:
	
       docker build -t <image-name-in-lowercase> .
       for example : docker build -t photosite .
	
* Once the image gets created use the below command to check existing images on the docker:
	
       docker images

       REPOSITORY            TAG        IMAGE ID       CREATED         SIZE
       anuparmar/photosite   latest   5fb62fcba376   10 hours ago    1.31GB
       basudha947/sample     latest   9b3d0253e303   12 hours ago    1.31GB
       shivani/photosite1    latest   d0c458d9dc71   14 hours ago    1.31GB
	
* Run the docker image:

        docker run -p 3000:3000 <image-name-in-lowercase>
        for example : docker run -p 3000:3000 photosite

* Application is now up and running on: `localhost:3000/users/index/` 

### Pushing the docker image to Docker Hub
* Once application is up and running on local pushed the image to  DockerHub from where **EC2** instance could fetch the image:
	
* > Using image id to tag the image:
		
         docker images

         docker tag <IMAGE ID> <REPOSITORY>:<TAG NAME>
         for example : docker tag 9b3d0253e303 basudha947/websystems:photosite
		
* > Then push the image to the Docker Hub repository:
		
         docker push basudha947/websystems

##  Launch AWS EC2 instance:

* Logged into **AWS console** via AWS Educate account
* Launched an EC2 instance with the below configuration:


		Amazon Machine Image: Amazon Linux 2 AMI as 
		Instance Type:t3.micro
		Configuration Security Group: Added new rule for Custom SSH with port 0-3000
		Review Instance Launch: Generated a new key pair::EC2-docker.pem and downloaded it		
		
* Once **EC2** instance was launched clicked into **View instances** to check the status of the instance created

##  Creation of IAM role for AWS S3 & EC2 instance 

* A new **IAM role** is required to connect **S3** from **EC2** instance so that when the Web application is launched on EC2 instance, EC2 instance could access to S3 bucket
* From AWS-Console created a new role `IAM-->Roles-->Create Role` with the below configuration:

		Choose a use case: EC2
		FilterPolicies: AmazonS3FullAccess
		RoleName: Full_S3_access_from_EC2
		
* From AWS-Console  `EC2-->Instances-->Select the instance created above-->Actions-->Security-->Modify IAM Role` then select **Full_S3_access_from_EC2** from drop down and **Save** it.

##  Launch Rails application an EC2 instance:

* Select the EC2 instance created for the Rails application and click on Connect.
* A new tab opens where the below commands are given in order to connect EC2 from the terminal:

		instance ID

		<instance>
		Open an SSH client.
		Locate your private key file. The key used to launch this instance is EC2-docker.pem
		Run this command, if necessary, to ensure your key is not publicly viewable.

 			chmod 400 EC2-docker.pem
		Connect to your instance using its Public DNS:

 		ec2-XXXX.compute-1.amazonaws.com
		Example:

 		ssh -i "EC2-docker.pem" ec2-user@XXXX.compute-1.amazonaws.com 

* Created a new folder on Desktop as EC2
* Moved the **Docker-EC2.pem** file from  Downloads to EC2 folder
* Open terminal changed path to cd /Users/Basudha/Desktop/EC2
* Within this path ran below commands:
	
		Changed the permission for Docker-EC2.pem file :
			chmod 400 Docker-EC2.pem
		
		Then SSH-ed to the  above path to connect to  EC2 instance:
			ssh -i "Docker-EC2.pem" ec2-user@XXXX.us-east-2.compute-1.amazonaws.com 
		
* > Once securely connected to the EC2 instance and ran the following commands to install Docker:
	
        // update the installed packages and package cache on the instance.
        sudo yum update -y
		
        // install the most recent Docker Engine package
        sudo amazon-linux-extras install docker
		
        // start the docker service
        sudo service docker start
		
        // add the ec2-user to the docker group so that one can execute Docker commands without using sudo
        sudo usermod -a -G docker ec2-user
		
        // log out and log back in again to pick up the new docker group permissions
        logout
		
        // login again
        ssh -i "ec2-docker.pem" ec2-user@XXX.us-east-2.compute.amazonaws.com
		
        // check the docker version
        docker --version
		
* Once Docker gets successfully installed login and pull the Docker image from Docker Hub:
	
		// create password fileto  store password
		vi password
		
		//login to Docker 
		sudo docker login --username basudha947 --password-stdin < ./password
		
		//Pull the Docker image for Photosite 
		docker pull basudha947/websystems:photosite
		
		//check the image
		docker images
		
		//run the docker image
		docker run -p 3000:3000 basudha947/websystems:photosite
	
* Once docker image is successfully running, click  on the Public IPv4 address with `<>:3000\users\index`

* Congratulations! Rails application for Photosite is up and running.
