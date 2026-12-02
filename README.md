AWS Enterprise Cloud Infrastructure Project

1. Project Introduction

I created this project using Amazon Web Services (AWS).

The main purpose of this project is to learn how to create and manage cloud infrastructure.

I deployed a simple Unit Converter website on AWS. Users can open the website through the Application Load Balancer.

2. Project Objectives

- Create a VPC.
- Create public and private subnets.
- Launch EC2 instances.
- Configure a Load Balancer.
- Set up Auto Scaling.
- Connect an RDS database.
- Use EFS and EBS for storage.
- Upload files to S3.
- Monitor servers using CloudWatch.
- Track activities using CloudTrail.

3. AWS Services Used

AWS Service| Simple Purpose
VPC| Creates a private network
EC2| Runs the application
Load Balancer| Distributes website traffic
Auto Scaling| Adds or removes servers when needed
RDS| Stores database information
EFS| Shares files between servers
EBS| Provides storage for a server
S3| Stores files
CloudWatch| Monitors server performance
CloudTrail| Records AWS activities
Systems Manager| Helps manage servers

4. How the Project Works

1. A user opens the website.
2. The Load Balancer receives the request.
3. It sends the request to a healthy EC2 server.
4. The EC2 server runs the Unit Converter application.
5. RDS, EFS, EBS and S3 provide database and storage services.
6. CloudWatch monitors the servers.
7. CloudTrail records AWS activities.

5. Project Testing

I tested the website through the Load Balancer.

I checked the health of the EC2 servers, tested the RDS connection, checked shared EFS files, tested EBS storage and uploaded a file to S3.

I also checked CloudWatch alarms and CloudTrail events.

6. Conclusion

Through this project, I learned how to create a VPC, launch EC2 instances, configure a Load Balancer, set up Auto Scaling, connect a database and use AWS storage and monitoring services.

This project gave me practical experience with AWS cloud infrastructure.
