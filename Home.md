# README

This README would normally document whatever steps are necessary to get the
application up and running.

Things you may want to cover:

` Rails Application Set up`

` System dependencies`

` Creation of S3 bucket under AWS-Console`

` Contenarization of Rails application in Docker`

` Creation od AWS EC2 instance`

` Installment of Docker on EC2 instance`

` Launching Photosite application using Docker container deployed within EC2 instance`



##  Modified the Gemfile and added below contents:

    gem 'aws-sdk-s3', require: false
    gem 'ox'
    gem 'uuid', '~> 2.3', '>= 2.3.8'
		
  Ran below commands:

    bundle install  
    bundle update


##  Modified photo_controller.rb to add below lines to connect to S3:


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
    

##  After Database migration below Schema file gets generated:

     ActiveRecord::Schema.define(version: 2021_02_21_213506) do
          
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
          
      create_table "users", force: :cascade do |t|
        t.string "first_name"
        t.string "last_name"
      end
           add_foreign_key "photos", "users"
     end
       

##  Configured the credentials.yml.enc file to add AWS credentials:


* > Ruby by default generates a credentials file that is encrypted along with a master key that is unique for each file. Run below command to edit the credentials file:

         EDITOR="code --wait" bin/rails credentials:edit

* > Sometimes the credentials.yml.enc gets corrupted. In such a scenario one needs to delete both can re-generate the credentials.yml.enc and master.key and ran the below  commands to regenerate both credentials  file with a new master key the below command:


        rails credentials: edit 

* > Then edit it to add AWS credentials using the below command:
   

        EDITOR="vim" bin/rails credentials:edit 

* > AWS credentials which is added in the crendential file is of below format:

      aws:
       access_key_id: "XXXX"
       secret_access_key: "XXXX"
       region: "us-east-1"
       dev:
         bucket: "BUCKET-NAME-DEV"
      prod:
         bucket: "BUCKET-NAME-PROD"
    
##  Added AWS details in storage.yaml file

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
 

##  AWS S3 Bucket creation

* > Logged into AWS console via AWS Educate account
* > Created a bucket in S3 named as::photobooth-rubyonrails
* > Uploaded all the Photosite images in the **S3** bucket and made each image public (referred QwikLabs Tutorial for S3 bucket)

![](https://github.com/basudha-hati/PhotoSite/blob/master/images/S3_Bucket.png)

