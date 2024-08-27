## This page will provide a quick text rundown of what we did to implement our solution. It is a less verbose version of our security walkthrough, and will not contain the same screenshots. However, there is a testing section on this page below!

### Summary

1) IAM:

We created hypothetical IAM users, as our accounts do not have adequate permissions to do so. We created hypothetical accounts for our administrators, who would monitor the platform. We also created hypothetical IAM roles allowing for the application server to read from the s3 bucket of images, and a role allowing the database server to read delete and write to the s3 bucket. We hypothetically enabled MFA.

2) Firewall Manager:

Hypothetically, we would create WAF rules to control access based on IP addresses, protect against SQL injection and cross-site scripting (XSS) attacks, and apply these rules by attaching a Web ACL. Instead, we directly changed the inbound and outbound rules on the ACLS, to only allow traffic from the organizations private network (to prevent outsiders from sshing into the bastion host if they gain the key, and consequently, potentially having access to the entire system). We set up VPC flow logs, and chose to log all traffic and send it to the cloudWatch logs.

3) AWS KMS: 

We wanted to encrypt volumes (storage) on our actual instances. We created a volume encryption key for the bastion host, a key for the application servers, and a key for the database servers. We then created snapshots of our current volumes, created a new snapshot that was encrypted based off of the initial volumes, then attached those volumes to our device, and ssh'ed and made them mount on launch. We also had other encryption keys, such as for the s3 bucket.

4) s3:

We previously set the bucket in our module 3 to not allow any public access. We also enabled versioning

5) CloudWatch:

We enabled cloudwatch through the CLI for all our instances, creating a config file, and started cloudwatch on starting of the instnace.

6) CloudTrail:

We chose to enable cloudtrail through the console. Here, we enabled logging into our s3 bucket that was created for storing our logs. We chose to log insight events.

7) AWS System Manager:

We used both the fleet manager and incident manager. We would hypothetically use the fleet manager to issue regular software patches if needed. Wed also configured escalation plans and create notifications, so that relevant people would be notified if an issue persists for over 30 minutes. 

8) Lambda and Rekognition

We created a lambda function linked to our s3 bucket of images, so that when an image was uploaded, it would scan it with Rekognition, and tag if it was a face or not. This would be useful for administrators as an easy way to check what each object in the bucket is, as well as notice any suspicious behavior if Rekognition was tagging a lot of non-images.

9) GuardDuty

We used GuardDuty to help provide additional monitoring support, and to provide actionable recommendations in the case of suspicious activity.

### Screenshots of Testing

Because we were not able to actually create our IAM roles, it hampered a bit of our testing. However, we would still like to add some screenshots. Other in depth screenshots of testing are on our walkthrough page, if you would like to see.

#### SSH Screenshots: 

1) Proper ssh access into bastion: 
![image](https://github.com/user-attachments/assets/80315589-97aa-477e-b946-902c241c2e9c)

2) Proper ssh access into application from bastion:
![image](https://github.com/user-attachments/assets/a9470ff3-3268-46ff-818e-1ab5955c40aa)

3) Proper ssh access into database from bastion:
![image](https://github.com/user-attachments/assets/24948a86-0e59-48f5-bd03-a3a5a4541ac2)

#### Encrypted volumes of all types of instances listed:

4) Bastion:

5) Application:

6) Database:

#### Bucket scanning and tagging 
7) Cloudtrail Logging present in Logging S3 Bucket:

8) Cloudwatch console: 

9) Image Upload Scan and Tag in Image S3 Bucket:

10) Malware scanning of ec2:
![image](https://github.com/user-attachments/assets/0a31b787-6962-427d-b526-b4199704b203)

