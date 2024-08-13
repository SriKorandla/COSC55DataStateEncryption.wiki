Link to Figma for architecture: https://www.figma.com/design/qM8nl0jNoHuFiSrpcfI3gr/COSC-55-Project-Milestone-2---Figma-Drawing?node-id=0-1&t=IQnaY51cOt2GPgnc-1
<img width="1277" alt="Screenshot 2024-08-12 at 9 35 10 PM" src="https://github.com/user-attachments/assets/1335f56e-e6ee-4d10-b948-788c402e065e">

To successfully deploy the cloud infrastructure for our organization using AWS, we will use a structured approach. The deployment begins with the use of Amazon Machine Images (AMIs), which we will use Amazon Linux. We will use this to stay consistent in configuration and settings across our EC2 instances. We will launch the EC2 instances with proper security groups, install necessary software such as Apache. For security groups, the EC2 instance in the public subnet will have a security group allowing SSH from trusted IP, while the instances in the private subnet will allow HTTP/s from the load balancer and connections within the VPC with specific ports. We will generate SSH key pairs for both application servers and the database server, as well as the public ec2 server. We will ensure that private keys are only to appropriate administrators, and grant access through Amazons IAM. 


We will create a Virtual Private Cloud (VPC) with a suitable CIDR block, and define both public and private subnets. We will attach an Internet Gateway to the VPC to enable internet access for the public subnet. We will use the NAT gateway, or Network Address Translation, to allow private networks to conncect to outside resources but not allow connection inwards.

Amazon S3 will be utilized for storing and managing unstructured data such as files, logs, and backups. To achieve this, separate S3 buckets will be created for different types of data, such as application logs, employee profile pictures, and database backups. These S3 buckets will have carefully configured bucket policies to restrict access and enforce server-side encryption (SSE) to secure data at rest. The Application Server will interact with S3 for tasks such as uploading and retrieving data, for example, storing employee profile pictures and saving references to these objects in the database. Additionally, S3 will serve as a storage solution for regular database backups, ensuring data durability and accessibility.

Amazon RDS (Relational Database Service) will be used to host the relational database for the application. The RDS instance will be launched in a private subnet. Security groups will be configured to allow only the Application Server to access the RDS instance, thereby restricting unauthorized access. Automated backups and snapshots will be configured, and these backups will be stored in S3 for added durability. The RDS instance will be encrypted using KMS, ensuring all data is securely stored. Additionally, CloudWatch will be employed to monitor the database’s performance, with alarms set to alert administrators of any potential performance issues.

Amazon KMS (Key Management Service) plays a crucial role in managing encryption keys to secure data at rest and in transit. Encryption keys will be generated and managed through KMS to secure data stored in S3 and RDS. For S3, SSE-KMS will be enabled to ensure all data is encrypted using KMS-managed keys. Similarly, KMS will be used to encrypt the RDS database, safeguarding all stored data. If the Application Server processes sensitive data, KMS can also be utilized to encrypt and decrypt data before storing it in S3 or the database.

In the deployment plan, Amazon CloudWatch will be utilized to monitor the performance and operational health of the deployed AWS resources, including the EC2 instances, RDS database, and S3 buckets. CloudWatch will collect and track metrics such as CPU utilization, memory usage, and network activity for the EC2 instances, providing real-time visibility into the application’s performance. Additionally, CloudWatch will be configured to monitor the RDS instance, tracking key metrics like database connections, read/write operations, and storage space, which will help ensure the database remains performant and reliable. Alarms will be set up within CloudWatch to automatically trigger notifications or scaling actions if any metrics exceed predefined thresholds. For instance, if CPU utilization on the application servers consistently stays high, an alarm can trigger an auto-scaling event to add more instances, ensuring the application can handle increased load. 

In the deployment plan, AWS CloudTrail will be utilized to enhance the security, auditing, and governance of the AWS environment. CloudTrail will be configured to capture detailed logs of all API calls and user activities across the deployed resources, including EC2 instances, RDS databases, S3 buckets, and other AWS services. By recording every action taken within the AWS account, CloudTrail provides a comprehensive audit trail that can be used to monitor compliance, investigate security incidents, and track changes to the environment. For instance, CloudTrail will log events such as the creation or deletion of EC2 instances, modifications to security groups, and any changes made to the configuration of the RDS database. These logs will be stored securely in an S3 bucket, where they can be reviewed and analyzed as needed. 


















