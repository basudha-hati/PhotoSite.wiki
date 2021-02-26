# README

This README would normally document whatever steps are necessary to get the
application up and running.

Things you may want to cover:

* Rails Application Set up

* System dependencies

* Creation of S3 bucket under AWS-Console

* Creating Docker image

* Creating an EC2 instance

* Installing Docker on EC2 instance

* Run Photosite web application on Rails within EC2 instance from Docker



# 1. Modified the Gemfile and added below contents:
		gem 'aws-sdk-s3', require: false
		gem 'ox'
		gem 'uuid', '~> 2.3', '>= 2.3.8'
		
  Ran below commands:

    bundle install  
    bundle update


# 3. Modified photo_controller.rb to add below lines to connect to S3:


	require 'rubygems'
	require 'bundler/setup'
	require 'aws-sdk-s3'
	require 'uuid'
	
	s3_client = Aws::S3::Client.new(region: 'us-east-1')
    signer = Aws::S3::Presigner.new(client: s3_client)
    @photos.each do |photo|
      fname = photo.file_name
      url = signer.presigned_url(
        :get_object,
        bucket: 'photobooth-rubyonrails',
        key: fname
      )
      photo.file_name = url
    end
    
# 3. Modified the rails & rake file by adding as : #!/usr/bin/env ruby
  	
# 4. Downloaded and ran the below commands as part of Amazon Active storage installation:

	rails active_storage:install
	rails generate scaffold post title:string body:string

# 5. Modified Schema file after installation:

     ActiveRecord::Schema.define(version: 2021_02_21_213506) do
     
      create_table "active_storage_attachments", force: :cascade do |t|
        t.string "name", null: false
        t.string "record_type", null: false
        t.integer "record_id", null: false
        t.integer "blob_id", null: false
        t.datetime "created_at", null: false
        t.index ["blob_id"], name: "index_active_storage_attachments_on_blob_id"
        t.index ["record_type", "record_id", "name", "blob_id"], name: "index_active_storage_attachments_uniqueness", unique: true
      end
     
      create_table "active_storage_blobs", force: :cascade do |t|
        t.string "key", null: false
        t.string "filename", null: false
        t.string "content_type"
        t.text "metadata"
        t.string "service_name", null: false
        t.bigint "byte_size", null: false
        t.string "checksum", null: false
        t.datetime "created_at", null: false
        t.index ["key"], name: "index_active_storage_blobs_on_key", unique: true
      end
     
      create_table "active_storage_variant_records", force: :cascade do |t|
        t.integer "blob_id", null: false
        t.string "variation_digest", null: false
        t.index ["blob_id", "variation_digest"], name: "index_active_storage_variant_records_uniqueness", unique: true
      end
     
      create_table "comments", force: :cascade do |t|
        t.date "date_time"
        t.string "comment_text"
        t.integer "user_id"
        t.integer "photo_id"
      end
     
      create_table "photos", force: :cascade do |t|
        t.integer "user_id"
        t.date "date_time"
        t.string "file_name"
      end
     
      create_table "posts", force: :cascade do |t|
        t.string "title"
        t.string "body"
        t.datetime "created_at", precision: 6, null: false
        t.datetime "updated_at", precision: 6, null: false
      end
     
      create_table "users", force: :cascade do |t|
        t.string "first_name"
        t.string "last_name"
      end
     
      add_foreign_key "active_storage_attachments", "active_storage_blobs", column: "blob_id"
      add_foreign_key "active_storage_variant_records", "active_storage_blobs", column: "blob_id"
      add_foreign_key "photos", "users"
     end
       

# 6. Configured the credentials.yml.enc file to add AWS credentials:

    ran below command: EDITOR="code --wait" bin/rails credentials:edit

In order to re-generate the cred file and open it rean below commands:

    rails credentials:edit #to create a new master key with credentials
    EDITOR="vim" bin/rails credentials:edit #Then run this to edit the cred file and added:
 
     aws:
      access_key_id: "XXXX"
      secret_access_key: "XXXX"
      region: "us-east-1"
      dev:
        bucket: "BUCKET-NAME-DEV"
      prod:
        bucket: "BUCKET-NAME-PROD"
    
# 7. Added below details in storage.yaml file

    amazon_dev:
      service: S3
      access_key_id: <%= Rails.application.credentials.aws[:access_key_id] %>
      secret_access_key:
      <%= Rails.application.credentials.aws[:secret_access_key] %>
      region: <%= Rails.application.credentials.aws[:region] %>
      bucket: <%= Rails.application.credentials.aws[:dev][:bucket] %>

    amazon_prod:
      service: S3
      access_key_id: <%= Rails.application.credentials.aws[:access_key_id] %>
      secret_access_key:
      <%= Rails.application.credentials.aws[:secret_access_key] %>
      region: <%= Rails.application.credentials.aws[:region] %>
      bucket: <%= Rails.application.credentials.aws[:prod][:bucket] %>
 
# 8. Modified both production.rb and develppment .rb to add below lines:

    config.active_storage.service = :amazon_prod

    config.active_storage.service = :amazon_dev

# 9. AWS S3 Bucket creation
* Logged into AWS console via AWS Educate account
* Created a bucket in S3 named::photobooth-rubyonrails
* Uploaded all the  Photosite images in the S3 bucket and made each image public (referred QwikLabs Tutorial for S3 bucket)

# 9. Docker set up in the local machine
* Launched Docker from terminal 
* Changed path to the directory where code for Photosite application on rails is stored
* Created Dockerfile as shown below:
		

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
	
	docker build -t sample .
	
* Checked the created using below command:
	
	docker images
	
* In order to connect Rails application to AWS S3 to fetch the photos passed AWS credentials from local system using below command:

	docker run -p 3000:3000 -e AWS_ACCESS_KEY_ID=<> -e AWS_SECRET_ACCESS_KEY=<> -e AWS_SESSION_TOKEN=<> -e REGISTRY_STORAGE_S3_REGION=us-east-1 -e REGISTRY_STORAGE_S3_BUCKET=photosite-on-rubyrails sample

* Application was up and running on:: localhost:3000/index/
* Once application was up and running on local pushed the image to  DockerHub from where EC2 instance could fetch the image:
	
	Using image id tag the image:
	
	docker images
	docker tag <IMAGE ID> basudha947/sample:<TAG NAME>
	
	Then image to the repository:
	
	docker push basudha947/sample

# 9. Launch AWS EC2 instance:

* Logged into AWS console via AWS Educate account
* Launched an EC2 instance with the below configuration:
		Amazon Machine Image:: Amazon Linux 2 AMI as 
		Instance Type::t3.micro
		Configuration Security Group: Added new rule for Custom SSH with port 0-3000
		Review Instance Launch: Generated a new key pair::EC2-docker.pem and downloaded it		
		
* Once EC2 instance was launched clicked into "View instances" to check the status of the instance created

# 9. Created IAM role & added  this role to EC2 instance so that EC2 instance could have full access to S3 buckets 

* A new IAM role is required to connect S3 from EC2 instance so that when the Web application is launched on EC2 instance, EC2 instance could access to S3 bucket
* From AWS-Console created a new role "IAM-->Roles-->Create Role" with the below configuration:
		Choose a use case: EC2
		FilterPolicies: AmazonS3FullAccess
		RoleName: Full_S3_access_from_EC2
		
* From AWS-Console  "EC2-->Instances-->Select the instance created above-->Actions-->Security-->Modify IAM Role" then select Full_S3_access_from_EC2 from drop down and "Save" it.

# 9. Connect EC2 instance, download Docker, pull Docker image from Docker Hub, and run the Rails application on an EC2 instance:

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
* Moved the EC2-docker.pem file from  Downloads to EC2 folder
* Open terminal changed path to cd /Users/Basudha/Desktop/EC2
* Within this path ran below commands:
	
	Changed the permission for EC2-docker.pem file :
		chmod 400 EC2-docker.pem
		
	Then SSH-ed to the  above path to connect to  EC2 instance:
		ssh -i "EC2-docker.pem" ec2-user@XXXX.us-east-2.compute-1.amazonaws.com 
		
	Once securely connected to the EC2 instance and ran the following commands to install Docker:
	
		// update
		sudo yum update -y
		
		// install most recent package
		sudo amazon-linux-extras install docker
		
		// start the service docker
		sudo service docker start
		
		// add the ec2-docker user to the group
		sudo usermod -a -G docker ec2-user
		
		// you need to logout to take affect
		logout
		
		// login again
		ssh -i "ec2-docker.pem" ec2-user@XXX.us-east-2.compute.amazonaws.com
		
		// check the docker version
		docker --version
		
	Once Docker gets successfully installed login and pull the Docker image from Docker Hub:
	
		// create password fileto  store password
		vi password
		
		//login to Docker 
		sudo docker login --username basudha947 --password-stdin < ./password
		
		//Pull the Docker image for Photosite 
		docker pull basudha947/sample:firsttry
		
		//check the image
		docker images
		
		//run the docker image
		docker run -p 3000:3000 basudha947/sample:firsttry
	
	Once the docker image is successfully running, click  on the Public IPv4 address with 3000

Congratulations! Rails application for Photosite is up and running 
		
		
		
		
		
		
		
		
		
		
		
		
		
		
		
		
		
* Uploaded all the  Photosite images in S3 bucket and made each images public (referred QwikLabs Tuitorial for S3 bucket)
https://runnable.com/docker/rails/dockerize-your-ruby-on-rails-application
https://medium.com/craft-academy/encrypted-credentials-in-ruby-on-rails-9db1f36d8570
https://medium.com/@aidan.hallett/reading-environment-variables-from-s3-in-a-docker-container-22599042207b

PhotositeS3Policy