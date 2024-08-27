# Initial Deployment Plan and diagram:
Link to Figma for architecture: https://www.figma.com/design/qM8nl0jNoHuFiSrpcfI3gr/COSC-55-Project-Milestone-2---Figma-Drawing?node-id=0-1&t=IQnaY51cOt2GPgnc-1
<img width="1277" alt="Screenshot 2024-08-12 at 9 35 10 PM" src="https://github.com/user-attachments/assets/1335f56e-e6ee-4d10-b948-788c402e065e">

To successfully deploy the cloud infrastructure for our organization using AWS, we will use a structured approach. Detail about the organizaiton is given on the homepage, but for a referesher, we are implementing an employee directory for employees at a company, and ensuring security through strict role management, backups, and server side encryption. 


We will create a Virtual Private Cloud (VPC) with a suitable CIDR block, and define both public and private subnets. We will attach an Internet Gateway to the VPC to enable internet access for the public subnet. We will use the NAT gateway, or Network Address Translation, to allow private networks to conncect to outside resources but not allow connection inwards. Additionally, we will require people even connecting to the public subnet to have some sort of privelge (will be dictated by Amazon IAM). The deployment of instances begins with the use of Amazon Machine Images (AMIs), which we will use Amazon Linux. We will use this to stay consistent in configuration and settings across our EC2 instances. We will launch the EC2 instances with proper security groups, install necessary software such as Apache. For security groups, the EC2 instance in the public subnet will have a security group allowing SSH from trusted IP, while the instances in the private subnet will allow HTTP/s from the load balancer and connections within the VPC with specific ports. We will generate SSH key pairs for both application servers and the database server, as well as the public ec2 server. We will ensure that private keys are only to appropriate administrators, and grant access through Amazons IAM. 




Amazon S3 will be utilized for storing and managing unstructured data such as image files and backups. To achieve this, separate S3 buckets will be created for different types of data, one for backups/logs, and one for the images of the application server. These S3 buckets will have carefully configured bucket policies to restrict access and enforce server-side encryption (SSE) to secure data at rest. The Application Server will interact with S3 for tasks such as uploading and retrieving data, for example, storing employee profile pictures and saving references to these objects in the database. Additionally, S3 will serve as a storage solution for regular database backups, ensuring data durability and accessibility.

We will not use Amazon RDS (Relational Database Service) for our database (will update diagram if not already updated), as we think we can get more learning from using EC2 and handling backups into buckets ourselves. We will use Amazons Application Load Balancer to provide each application server with an even load while maintaining proper security practices.

Amazon KMS (Key Management Service) plays a crucial role in managing encryption keys to secure data at rest and in transit. Encryption keys will be generated and managed through KMS to secure data stored in S3 and RDS. For S3, SSE-KMS will be enabled to ensure all data is encrypted using KMS-managed keys. Similarly, KMS will be used to encrypt the RDS database, safeguarding all stored data. If the Application Server processes sensitive data, KMS can also be utilized to encrypt and decrypt data before storing it in S3 or the database.

In the deployment plan, Amazon CloudWatch will be utilized to monitor the performance and operational health of the deployed AWS resources, including the EC2 instances, RDS database, and S3 buckets. CloudWatch will collect and track metrics such as CPU utilization, memory usage, and network activity for the EC2 instances, providing real-time visibility into the application’s performance. Additionally, CloudWatch will be configured to monitor the RDS instance, tracking key metrics like database connections, read/write operations, and storage space, which will help ensure the database remains performant and reliable. Alarms will be set up within CloudWatch to automatically trigger notifications or scaling actions if any metrics exceed predefined thresholds. For instance, if CPU utilization on the application servers consistently stays high, an alarm can trigger an auto-scaling event to add more instances, ensuring the application can handle increased load. 

In the deployment plan, AWS CloudTrail will be utilized to enhance the security, auditing, and governance of the AWS environment. CloudTrail will be configured to capture detailed logs of all API calls and user activities across the deployed resources, including EC2 instances,S3 buckets, and other AWS services. By recording every action taken within the AWS account, CloudTrail provides a comprehensive audit trail that can be used to monitor compliance, investigate security incidents, and track changes to the environment. For instance, CloudTrail will log events such as the creation or deletion of EC2 instances, and modifications to security groups. These logs will be stored securely in an S3 bucket, where they can be reviewed and analyzed as needed. 


# Actual Deployment Plan and diagram:
Link: https://www.figma.com/design/vezLn2Z5RhGaI9w8FChBA0/COSC-55-Project-Milestone-2-Final---Figma-Drawing?node-id=0-1&t=JdSYtqYydm4PX8c2-1
![Screenshot 2024-08-27 at 10 51 04 AM](https://github.com/user-attachments/assets/fe315b90-31fd-413a-b632-fe5253d9d620)

Our actual implementation greatly differed from our planned, so we recreated a new diagram. We will comment here on what we did differently than planned. We did not end up using an elastic load balancer, but ended up using a few more AWS resources out of curiosity. Additional resources we used were Systems Manager, Firewall Manager, Lambda, Rekognition. AWS Lambda was set up to trigger an AWS Rekognition call when an image was uploaded to the S3 bucket to determine if they contained a face, and tag accordingly.To enhance our security posture, we utilized AWS GuardDuty to continuously monitor our AWS environment for potential security threats and suspicious activities, providing proactive threat detection and alerts, while allowing for manual scans of ec2 instances and such. Additionally, we configured AWS Firewall Manager. AWS Systems Manager was instrumental in automating and managing our AWS infrastructure; we used it to help develop hypothetical escalation plans and notify certain administrators on failure of some systems. Together, these AWS services helped us build a robust and secure application infrastructure with more monitoring capabilities than our initial plan.
















