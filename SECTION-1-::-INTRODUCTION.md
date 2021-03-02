## Project R_AWS - Simple PhotoSite in Ruby on Rails deploying on AWS EC2

### CS-651 WEB SYSTEMS

### Submitted by:
> Anu Parmar (vg2268)

> Basudha Hati (qh8622)

> Shivani Pathak (gh6976)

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

https://youtu.be/6kZ8TC8T2xg
