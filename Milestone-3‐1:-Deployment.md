Deployment of our project went fairly smooth; the hardest part was getting started! We couldnt help but start to implement some security solutions in this milestone to take some of the work off of us later. We set up a brand new VPC with two subnets: a public subnet and a private subnet. The idea was that the database would love on the private subnet, and only be connected to the application server, which itself was only connected to by the bastion host. Here is the vpc below.
![Screenshot 2024-08-17 at 9 29 57 PM](https://github.com/user-attachments/assets/71764fcb-ba1e-4ae7-ae97-101d8e0d48b6)

These are the subnets: one public and one private:
![Screenshot 2024-08-17 at 9 30 51 PM](https://github.com/user-attachments/assets/f75a4e05-3a71-43f8-a42c-9870e165c104)

After this, we went on to connect the public subnet to the New Internet gateway we created:
![Screenshot 2024-08-17 at 9 32 46 PM](https://github.com/user-attachments/assets/54319c65-9057-4919-9917-0e9e1686b1cb)

And the private subnnet to the NAT Gateway (we also connected the route tables here):
![Screenshot 2024-08-17 at 9 34 46 PM](https://github.com/user-attachments/assets/fc612d0a-e349-4cbb-9caa-ab8ae5a5a320)

Now, we move into creating our security groups. We create one for the bastion host, one for application servers, and one for the database servers. We have screenshots of all of our groups below:
![Screenshot 2024-08-17 at 9 38 05 PM](https://github.com/user-attachments/assets/bc38af41-84c8-4b2b-8b2d-edfb7b17ab14)


![Screenshot 2024-08-17 at 9 38 22 PM](https://github.com/user-attachments/assets/af99bb70-3799-4d3c-9374-2c58fdec0e2b)
![Screenshot 2024-08-17 at 9 39 13 PM](https://github.com/user-attachments/assets/7818b5a6-f115-46c4-8c5a-efd7f8362a83)

As you can see, we have created rules so that only certain security groups can have ssh/other access to some instances. Note the port 3306 on the Database security group; this is the default port used for MySQL connections and such. Also note the cool feature of assigning certain instances being able to access other instances through security groups; we thought this was clever and very helpful!

After this, we simply create our instances! We will only use 4 instances: a bastion host, two application servers, and a database server. In theory, two application servers are not needed, as one instance can clearly handle the 60-80 employee organization if configured with enough compute + memory, but we wanted to use a load balancer. Here is a screenshot of the instances: 
![Screenshot 2024-08-17 at 9 42 48 PM](https://github.com/user-attachments/assets/01b6cb9c-fc8d-4589-b708-bc032f8ccfdc)


We also attach elastic IPs to our instances, so that for our application servers, we can view the served html/php.
![Screenshot 2024-08-17 at 9 43 36 PM](https://github.com/user-attachments/assets/ea92a4c3-9f44-4807-a585-f44d80d19ff1)

Now, we want to install software on our instances! We installed apache on our application servers along with mariadb client, and on our databse server, we installed the mariadb-server and created a DB, tables, and a user account for authentication on the client side.

On our application servers, we created quick php + html scripts to display information from the db. We know that we dont need to implement a lot of software, but we wanted our system to function in some way! Essentially, our database stores names, contact information, and image urls, which are displayed by the application servers. Here is our quick script, and our db on our database server shown through commands:


![Screenshot 2024-08-17 at 9 46 30 PM](https://github.com/user-attachments/assets/5eb557ad-deb0-4351-a905-5be616af7ed0)
![Screenshot 2024-08-17 at 9 50 25 PM](https://github.com/user-attachments/assets/16836fb9-ba78-494e-a873-b7fb062e42fa)

We also wanted to set up a load balancer to distribute through the two servers if needed (unecessary in practical use, but good practice!). However, we could not get it working, as it needs two public subnets from different regions, which we did not realize Our vpc would only let us create a subnet for one region, shown below. We realzied that having two different VPCs would not make sense for our organization who is simply using this cloud for their employee directory, so we abandoned this idea. We have attached screenshots of us trying however. Here is our screenshots:
![Screenshot 2024-08-17 at 9 52 28 PM](https://github.com/user-attachments/assets/b4847487-4d9e-4ad4-9903-79d3f877272d)
![Screenshot 2024-08-26 at 12 52 13 PM](https://github.com/user-attachments/assets/d6e63b3a-6f81-47fa-baf5-1ab7abf0a7ec)


Next, we set up two S3 buckets one to storeimages of the people in the directory (application side), and one for backups:
![Screenshot 2024-08-17 at 10 04 26 PM](https://github.com/user-attachments/assets/c2909acb-dcce-4b86-b591-43d03e3a942b)


For now, we set up the bucket with Default Amazon Server side encryption, but will change it during milestone 4 for security purposes. In Milestone 4, we will further ensure security by encrypting data at rest with KMS, create logging + system status functionality with cloudtrail and cloudwatch with the s3 buckets, and use IAM to restrict access to the public subnet to the intended userbase (the company's employees). We will also use Amazon Certificate Manager. For now, we have set up a preliminary cloud environment with some Security!