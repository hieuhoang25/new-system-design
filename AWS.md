# AWS Services Every Developer Should Learn
## 1. Compute: Run your code
**Serivce**
1. EC2(Elastic Compute Colud)
- Use Case: Virtual Servers 
- Why it matters: Full control over compute; good for custom environments.
2. Lambda
- Use Case: Serverless functions 
- Why it matters: Run backend logic without managing servers
3. Elastic Beanstalk
- Use Case: PaaS for web apps
- Why it matters: Deploy apps in Node.js, Python, Java, etc, ..., quickly
4. ECS/EKS
- Use case: Docker/Kubernetes
- Why it matters: Run containerized apps at scale
## 2. Storage: Store files or Assets
**Serivce**
1. S3 (Simple Storage Service)	
- Use case: Static files, assets, uploads	
- Why it matters: Scalable, durable object storage
2. EBS(Elastic Block Store)
- Use case: Disk for EC2 instances
- Why it matters: Used as volumes on EC2
3. EFS (Elastic File System) 
- Use case: shared file system
- Why it matters: Mount across multiple EC2 instances

## 3. Databases: Store Application Data
**Serivce**
1. RDS(Relational Database Service)
- Use case: SQL
- Why it matters: MySQL, PostgreSQL, etc., managed by AWS
2. DynamoDB
- Use case: NOSQL 
- Why it matters: Fast, serverless, key-value data
3. Aurora 
- Use case: SQL 
- Why it matters: High-performance, compatible with MySQL/Postgres
4. ElastiCache
- Use case: In-memory	 
- Why it matters: Redis or Memcached for caching

## 4. Networking & APIs
1. API Gateway	
- Use case: Expose REST/HTTP APIs
- Why it matters: Frontend for Lambda or backend services
2. Route 53
- Use case: Domain routing	
- Why it matters: DNS and traffic control
3. VPC(Virtual Private Cloud)
- Use case: Network setup
- Why it matters: Controls networking and secutity zones
4. CloudFont:
- Use case: CDN
- Why it matters: 	Fast global content delivery (works with S3/static files)

## 5. Identity & Acess (IAM)
1. IAM(Identity & Access Management) : Secure your services with users, roles, policies
2. Cognito: Add user sign-up/login to your app
3 .Secrets Manager: Store API keys, DB Credentials securely 

## 6. Devops & CI/CD
1. CodeCommit : Git repositories
2. CodeBuild: Build and test code
3. CodeDeploy: Deploy to EC2, Lambda, etc
4. CodePipeline: Automate CI/CD workflows

## 7. Monitoring & Logging 
1. CloudWatch : Logs, metrics, dashboards
2. X-ray : Distributed tracing for apps
3. CloudTrail: Audit logs of AWS actions

# The AWS Tech Stack
![alt text](image-178.png)
1. Frontend 
Static website are hosted on S3 and served globally via CloudFront for low latency. Other services that support the frontend development include Amplify, Cognite, Device Farm.
2. API Layer
API Gateway and AppSync expose REST and GraphQL APIs with built-in security and throttling. Other services that work in this area are Lambda, ELB, and CloudFront.
3. Application Layer
This layer hosts business logic. Some services that are important in this layer are Fargate, EKS, Lambda, EventBridge, Step Functions, SNS, and SQS.
4. Media and File Handling 
Media is uploaded to S3, transcoded via Elastic Transcoder, and analyzed using Rekognition for moderation. CloudFront signed URLs ensure secure delivery of videos and files to authenticated users.
5. Data Layer
The primary services for this layer are Aurora, Dynamo DB, ElastiCache, Nepture, and OpenSearch.
6. Security and Identity
Some Aws services that help in this layer of the stack are IAM, Cognito, WAF, KMS, Secrets Manager, and CloudTrail.
7. Observability and Monitoring
CloudWatch monitors logs, metrics, and alarms. X-Ray provides tracing of request paths. CloudTrail captures API calls. Config ensures compliance, and GuardDuty detects security threats.
8. CI/CD and DevOps
The key services used in this layer are CodeCommit, CodeBuild, CodeDeploy, CodePipeline, CloudFormation, ECR, and SSM.
9. Multi-Region Networking
Route 53 and Global Accelerator ensure fast DNS and global routing. VPC segments the network while NAT and Transit Gateways handle secure traffic flow. AWS Backup provides disaster recovery across regions.