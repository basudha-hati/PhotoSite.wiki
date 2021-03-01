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
	
* Checked the created image using below command:
	
		docker images

                It'll display existing images on the system as follows:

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
	
		Using image id tag the image:
		
		docker images

		docker tag <IMAGE ID> <REPOSITORY>:<TAG NAME>
                for example : docker tag 9b3d0253e303 basudha947/sample:example
		
		Then push the image to the repository:
		
		docker push basudha947/sample


