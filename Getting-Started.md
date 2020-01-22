# Introduction

This is a practice project in implementing various AWS services to achieve a mostly-stateless design with a basic PHP web server returning the results of authentication requests. 

The prose describes a company called "Cloud Computing Academy" that requires a notification system built on AWS that can be used to detect duplicate submissions of a student's work that will be uploaded into a cloud server.

Below are the project requirements:
- Students need to be able to login to the site via authentication
- Students can then upload their submitted work into a cloud server
- If multiple Students submit the same document to the server, a SMS and email notification is sent to the server Admin


## Stack Brief

Since this is a AWS services demo, most of the front end is served by minimal functional design with only a PHP web server used for user authentication.

Web stack: HTML/JS/PHP

AWS Services used:
- Lambda
- SNS/Push Notifications
- S3/Glacier
- RDS

# Getting Started

This project requires the use of both Composer ([here](https://getcomposer.org/)) and the associated PHP SDK ([here](https://aws.amazon.com/sdk-for-php/)) from AWS for the project to work.

You'll also need to generate a public-private key that you can generate from your AWS account under "My Security Credentials" that will be used to authenticate the admin

Modifications to the code are required to run the project for authentication purposes. Below are the things that you'll need to modify:

### Lambda function.py

S3 bucket name and public-private key. DynamoDB table name.

![](https://i.imgur.com/MTKOpW1.png)

### doLogin.php

PHP connection via mysqli to a SQL database. A user table will also need to be generated with both username and password.

![](https://i.imgur.com/Q0zJEOl.png)

### upload.php

S3 bucket name and public-private key.

![](https://i.imgur.com/zjr0YAm.png)

# Design

![](https://i.imgur.com/cjHzImD.png)

The design of the project is fairly simple. After authentication, students can navigate to upload.php to upload their desired files. The files will then be uploaded into the desired S3 bucket. 

Simple backup and security has also been implemented in the form of IAM access and glacier policies Together with AWS CloudFormation in the event that forklifting is required.

![](https://i.imgur.com/yqTXa1W.png)

An event listener attached to the S3 bucket listening to the PUT SQL command now triggers the Lambda function to run.

![](https://i.imgur.com/yTlaS8o.png)

In this instance, I am running a python script trigger. Via boto3/noSQL/dynamoDB, a query is made to the RDS database to check if the ETag/md5 of the object matches any particular string in the database. If there is, the duplicate flag will be set to true and returns the result. If there isn't, duplicate flag and query returns false and moves the file to another S3 bucket.

![](https://i.imgur.com/zJG8BFy.png)

![](https://i.imgur.com/zuBn12X.png)

If there is a duplicate, an SNS notification sent via email and SMS to the appropriate subscribers (the server Admin, in this case)

![](https://i.imgur.com/QxhoFXo.png)

![](https://i.imgur.com/r3dPWfd.png)

# Known Bugs

A Duplicate object notification might sometimes trigger multiple times on a single file





