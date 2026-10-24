# AWS Services — Learning Checklist

#ai-written

Ranked by usefulness for small-team AWS platform work (multi-account org, ECS apps, Postgres, SSO, Terraform), not by whether we use it today. Eager ≈ Solutions Architect Associate + Security Specialty.
- ⭐ **Eager learn** — core to the work
- 💤 **Lazy learn** — learn on demand
- ❌ **Don't learn** — irrelevant or retired
- ✅ = used in `platform-automation` — worked example there

---

## ⭐ Eager Learn

### Account & governance
- [ ] AWS Organizations ✅
- [ ] IAM ✅
- [ ] IAM Identity Center ✅
- [ ] CloudTrail ✅
- [ ] AWS Config
- [ ] Control Tower *(standard landing zone; rejected in ADR 0034)*
- [ ] Service Quotas ✅
- [ ] Resource Access Manager (RAM)
- [ ] AWS Artifact

### Security & compliance
- [ ] Key Management Service (KMS) ✅
- [ ] Secrets Manager *(vs SSM Parameter Store)*
- [ ] Amazon Inspector ✅
- [ ] GuardDuty
- [ ] Security Hub / Security Hub CSPM
- [ ] Amazon Macie *(PII discovery in S3 — legal docs)*
- [ ] WAF & Shield
- [ ] Certificate Manager (ACM) ✅

### Networking
- [ ] VPC ✅
- [ ] Elastic Load Balancing (ALB/NLB) ✅
- [ ] Route 53 ✅
- [ ] CloudFront
- [ ] API Gateway ✅
- [ ] Client VPN / Verified Access *(private-subnet access without a bastion)*

### Compute & containers
- [ ] Elastic Container Service (ECS) / Fargate ✅
- [ ] Elastic Container Registry (ECR) ✅
- [ ] Lambda ✅
- [ ] EC2 ✅
- [ ] Application Auto Scaling ✅

### Storage & backup
- [ ] S3 ✅
- [ ] AWS Backup
- [ ] EFS

### Database
- [ ] Aurora and RDS ✅
- [ ] ElastiCache ✅
- [ ] DynamoDB

### App identity
- [ ] Cognito ✅

### Integration & events
- [ ] Amazon EventBridge ✅
- [ ] Simple Notification Service (SNS) ✅
- [ ] Simple Queue Service (SQS) ✅
- [ ] Step Functions
- [ ] Amazon Simple Email Service (SES) *(transactional email, Cognito past 50/day)*

### Operations & IaC
- [ ] CloudWatch ✅
- [ ] Systems Manager ✅
- [ ] Amazon Q Developer in chat applications ✅ *(formerly AWS Chatbot)*
- [ ] CloudFormation *(at least to read — Terraform is primary)*
- [ ] AWS Health Dashboard
- [ ] Trusted Advisor
- [ ] Resource Groups & Tag Editor

### Cost & billing
- [ ] Billing and Cost Management ✅
- [ ] Savings Plans / Reserved Instances
- [ ] AWS Compute Optimizer
- [ ] AWS Marketplace

### Analytics & AI
- [ ] Athena *(querying CloudTrail / ALB / flow logs in S3)*
- [ ] Amazon Bedrock ✅
- [ ] Amazon Textract ✅ *(legal doc OCR)*

---

## 💤 Lazy Learn

### Compute & containers
- [ ] Elastic Kubernetes Service (EKS) *(common in client environments)*
- [ ] Batch
- [ ] AWS App Runner
- [ ] Elastic Beanstalk
- [ ] Lightsail
- [ ] EC2 Image Builder
- [ ] AWS Outposts
- [ ] Serverless Application Repository

### Storage
- [ ] S3 Glacier
- [ ] FSx
- [ ] Storage Gateway
- [ ] AWS Elastic Disaster Recovery
- [ ] Recycle Bin

### Database
- [ ] Aurora DSQL
- [ ] Amazon DocumentDB
- [ ] Amazon MemoryDB
- [ ] Neptune
- [ ] Amazon Keyspaces
- [ ] Amazon Timestream

### Migration & transfer
- [ ] Database Migration Service (DMS)
- [ ] DataSync
- [ ] AWS Transfer Family
- [ ] AWS Application Migration Service
- [ ] AWS Migration Hub
- [ ] Application Discovery Service
- [ ] AWS Snow Family

### Networking
- [ ] Transit Gateway *(once VPCs in several accounts need to talk)*
- [ ] AWS Network Firewall
- [ ] Direct Connect
- [ ] Global Accelerator
- [ ] AWS Cloud Map
- [ ] Application Recovery Controller

### Security & identity
- [ ] Detective
- [ ] AWS Security Incident Response
- [ ] AWS Firewall Manager
- [ ] AWS Audit Manager
- [ ] Security Lake
- [ ] Directory Service
- [ ] AWS Private Certificate Authority
- [ ] Amazon Verified Permissions
- [ ] AWS Signer
- [ ] CloudHSM

### Management & governance
- [ ] AWS Resource Explorer
- [ ] AWS User Notifications
- [ ] Incident Manager
- [ ] AWS Well-Architected Tool
- [ ] AWS Resilience Hub
- [ ] Service Catalog
- [ ] AWS Auto Scaling
- [ ] AWS License Manager
- [ ] Launch Wizard
- [ ] AWS Proton
- [ ] Amazon Grafana / Amazon Prometheus *(if observability standardises on AWS)*

### Application integration
- [ ] Amazon MQ
- [ ] Amazon AppFlow
- [ ] Managed Apache Airflow (MWAA)
- [ ] AWS B2B Data Interchange
- [ ] SWF

### Analytics
- [ ] AWS Glue
- [ ] Amazon Data Firehose
- [ ] Kinesis
- [ ] Amazon OpenSearch Service
- [ ] QuickSight
- [ ] Amazon Redshift
- [ ] EMR

### Developer tools
- [ ] CloudShell
- [ ] X-Ray
- [ ] AWS AppConfig
- [ ] AWS FIS (Fault Injection Simulator)
- [ ] CodeArtifact
- [ ] CodeBuild / CodeDeploy / CodePipeline / CodeCommit *(for client environments)*
- [ ] Infrastructure Composer

### ML
- [ ] Amazon Q Developer
- [ ] Amazon Comprehend
- [ ] Amazon Transcribe
- [ ] Amazon Translate
- [ ] Amazon Polly
- [ ] Amazon SageMaker AI

### Front-end / mobile
- [ ] AWS Amplify *(rejected in ADR 0039)*
- [ ] AWS AppSync
- [ ] Amazon Location Service
- [ ] Device Farm

### Business apps & end-user computing
- [ ] AWS End User Messaging *(SMS/push — Pinpoint's successor)*
- [ ] WorkSpaces
- [ ] WorkSpaces Secure Browser
- [ ] WorkSpaces Thin Client
- [ ] WorkSpaces Applications
- [ ] Amazon Connect Customer
- [ ] Amazon Connect Health
- [ ] Amazon Connect Decisions
- [ ] Amazon WorkMail
- [ ] AWS AppFabric

### Customer enablement
- [ ] Support *(plan tiers gate Trusted Advisor checks)*
- [ ] AWS re:Post Private
- [ ] AWS IQ

---

## ❌ Don't Learn

### Being retired
- [ ] ~~Amazon Pinpoint~~ *(end of support Oct 2026 — use End User Messaging / SES)*
- [ ] ~~AWS App Mesh~~ *(discontinued; ECS Service Connect replaces it)*
- [ ] ~~Amazon WorkDocs~~
- [ ] ~~Cloud9~~

### Media services
- [ ] ~~Kinesis Video Streams~~
- [ ] ~~MediaConvert~~
- [ ] ~~MediaLive~~
- [ ] ~~MediaPackage~~
- [ ] ~~MediaStore~~
- [ ] ~~MediaTailor~~
- [ ] ~~MediaConnect~~
- [ ] ~~Elemental Appliances & Software~~
- [ ] ~~Elemental Inference~~
- [ ] ~~Amazon Interactive Video Service~~
- [ ] ~~AWS Deadline Cloud~~

### IoT
- [ ] ~~IoT Core~~
- [ ] ~~IoT Device Defender~~
- [ ] ~~IoT Device Management~~
- [ ] ~~IoT Greengrass~~
- [ ] ~~IoT SiteWise~~
- [ ] ~~IoT TwinMaker~~
- [ ] ~~IoT Events~~
- [ ] ~~AWS IoT FleetWise~~

### Game development
- [ ] ~~Amazon GameLift Servers~~
- [ ] ~~Amazon GameLift Streams~~

### Robotics / satellite / quantum / blockchain
- [ ] ~~Ground Station~~
- [ ] ~~Amazon Braket~~
- [ ] ~~Amazon Managed Blockchain~~

### Specialised industry
- [ ] ~~AWS HealthLake~~
- [ ] ~~AWS HealthOmics~~
- [ ] ~~AWS HealthImaging~~
- [ ] ~~Amazon Comprehend Medical~~
- [ ] ~~Amazon Bio Discovery~~
- [ ] ~~AWS for SAP~~
- [ ] ~~AWS Mainframe Modernization~~
- [ ] ~~AWS Telco Network Builder~~
- [ ] ~~RTB Fabric~~
- [ ] ~~Amazon Elastic VMware Service~~
- [ ] ~~Oracle Database@AWS~~
- [ ] ~~Red Hat OpenShift Service on AWS~~
- [ ] ~~Parallel Computing Service~~
- [ ] ~~AWS Panorama~~
- [ ] ~~Amazon Monitron~~
- [ ] ~~Amazon Lookout for Equipment~~

### Niche ML
- [ ] ~~Amazon Augmented AI (A2I)~~
- [ ] ~~Amazon Forecast~~
- [ ] ~~Amazon Fraud Detector~~
- [ ] ~~Amazon Kendra~~
- [ ] ~~Amazon Personalize~~
- [ ] ~~Amazon Rekognition~~
- [ ] ~~Amazon Lex~~
- [ ] ~~Amazon CodeGuru~~
- [ ] ~~Amazon DevOps Guru~~
- [ ] ~~Amazon Q Business~~
- [ ] ~~Amazon Q~~
- [ ] ~~Amazon Nova Act~~
- [ ] ~~Amazon Bedrock AgentCore~~

### Niche analytics
- [ ] ~~CloudSearch~~
- [ ] ~~AWS Data Exchange~~
- [ ] ~~AWS Lake Formation~~
- [ ] ~~MSK~~
- [ ] ~~AWS Glue DataBrew~~
- [ ] ~~Amazon FinSpace~~
- [ ] ~~Managed Apache Flink~~
- [ ] ~~AWS Clean Rooms~~
- [ ] ~~Amazon SageMaker (the new unified one)~~
- [ ] ~~AWS Entity Resolution~~
- [ ] ~~Amazon DataZone~~
- [ ] ~~Amazon Quick~~

### Misc
- [ ] ~~AWS Wickr~~
- [ ] ~~Amazon Chime~~
- [ ] ~~Amazon Chime SDK~~
- [ ] ~~AWS Global View~~
- [ ] ~~Amazon Route 53 Global Resolver~~
- [ ] ~~AWS Data Transfer Terminal~~
- [ ] ~~AWS Transform~~
- [ ] ~~AWS App Studio~~
- [ ] ~~AWS DevOps Agent~~
- [ ] ~~Amazon CodeCatalyst~~
- [ ] ~~Kiro~~
- [ ] ~~AWS Payment Cryptography~~
- [ ] ~~AWS Security Agent~~
- [ ] ~~AWS Billing Conductor~~
- [ ] ~~Activate for Startups~~
- [ ] ~~Managed Services~~
- [ ] ~~AWS Sustainability~~
- [ ] ~~AWS Partner Central~~
