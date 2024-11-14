**old version, to be revised**

The supported AWS services are (at least in the development branch) :

| Domain          | Service Name          | Comments                                | Tested           |
| --------------- | --------------------- | --------------------------------------- |:----------------:|
|compute| _**ec2**_             |Elastic Compute Cloud                    |:heavy_check_mark:    |
|compute| _**network**_         |interfaces within ec2                    |:heavy_check_mark:    |
|compute| _**ebs**_             |Elastic Block Store within ec2           |:heavy_check_mark:    |
|compute| _**lambda**_          |Serverless functions                     |:heavy_check_mark:    |
|compute| _**lightsail**_       |with ip                                  |:heavy_check_mark:    |
|compute| _**batch**_           |Batch jobs service                       |:heavy_check_mark: |
|compute| _**elasticbeanstalk**_|Web Applications deployment              |:heavy_check_mark:    |
|compute| _**serverlessrepo**_|Serverless Application Repository             |:heavy_check_mark:    |
|compute| _**outposts**_|AWS Outposts             |:question:    |
|container| _**ecs**_             |Elastic Container Service                |:x: services|
|container| _**eks**_             |Elastic Container Service for Kubernetes |:heavy_check_mark: |
|container| _**ecr**_             |Elastic Container Registry |:heavy_check_mark: |
|storage| _**s3**_              |Simple cloud Storage Service             |:heavy_check_mark:    |
|storage| _**efs**_             |Elastic File System                      |:heavy_check_mark:    |
|storage| _**glacier**_         |Cold storage                             |:heavy_check_mark:    |
|storage| _**storagegateway**_  |Connecting service for storage           |:heavy_check_mark: |
|storage| _**fsx**_  |FSx  (File storage)           |:heavy_check_mark: |
|database| _**rds**_             |Relational Database Service              |:heavy_check_mark:    |
|database| _**dynamodb**_        |NoSQL database                           |:heavy_check_mark:    |
|database| _**neptune**_         |:exclamation: instances are listed in RDS   |:heavy_check_mark:    |
|database| _**elasticache**_     |Memcached/redis service                  |:heavy_check_mark: |
|database| _**redshift**_        |Data warehouse service                   |:heavy_check_mark: |
|database| _**docdb**_        |DocumentDB                   |:heavy_check_mark: |
|database| _**qldb**_        |Ledger QLDB                   |:question: |
|database| _**memorydb**_        |MemoryDB for Redis          |:question: |
|database| _**timestream**_        |Timestream                   |:question: |
|network| _**vpc**_             |Virtual Private Cloud, within ec2        |:heavy_check_mark:    |
|network| _**apigateway**_      |API service (network)                    |:heavy_check_mark:    |
|network| _**route53**_         |DNS Services (+ route53domains=          |:white_check_mark: |
|network| _**cloudfront**_      |content delivery network                 |:white_check_mark: |
|network| _**elb**_             |Elastic Load Balancer                    |:white_check_mark: |
|network| _**elbv2**_           |Elastic Load Balancer v2                 |:white_check_mark: |
|billing| _ce_                  |Cost Explorer                            |Still experimental|
|security| _**kms**_             |Key Management Service                   |:heavy_check_mark:    |
|security| _**clouddirectory**_  |Directory services                       |:question:   |
|security| _**acm**_             |Certificate manager                      |:question:   |
|security| _**acm-pca**_         |Private Certificate Authority            |:question:   |
|security| _**secrets**_         |Secrets Manager                          |:heavy_check_mark: |
|security| _**hsm**_             |CloudHSM (clusters, hsms, luna clients)  |:heavy_check_mark:         |
|security| _**guardduty**_             |GuardDuty (detectors))  |:heavy_check_mark:         |
|security| _**WAF**_         |WAF, WAFv2, WAF-Regional            |:question:   |
|develop.| _**codestar**_        |Software development activities          |:question:   |
|develop.| _**codecommit**_        |CodeCommit          |:question:   |
|develop.| _**codeartifact**_        |CodeArtifact          |:x: IAM issue  |
|business| _**alexa**_           |Alexa for business                       |:question:   |
|business| _**workmail**_        |Business mail                            |:question:   |
|managmnt.| _**autoscaling**_     |Autoscaling plans                        |:heavy_check_mark:    |
|managmnt.| _**cloudformation**_  |Infrastructure resources describing      |:heavy_check_mark:    |
|managmnt.| _**cloudtrail**_      |Logging/auditing                         |:heavy_check_mark:    |
|managmnt.| _**cloudwatch**_      |Monitoring services                      |:heavy_check_mark:    |
|integration| _**mq**_             |Message broker                     |:heavy_check_mark: |
|integration| _**sqs**_             |Simple Queue Service                     |:heavy_check_mark: |
|integration| _**sns**_             |Simple Notification Service              |:heavy_check_mark: |
|integration| _**stepfunctions**_   |Step Functions              |:heavy_check_mark: |
|integration| _**events**_   |EventBridge              |:question: |
|integration| _**appflow**_   |AppFlow|:question: |
|analytics| _**emr**_             |Elastic Map Reduce                       |:white_check_mark: |
|analytics| _**es**_              |Elasticsearch Service                    |:heavy_check_mark: |
|analytics| _**cloudsearch**_     |Cloudsearch Service                      |:heavy_check_mark: |
|analytics| _**datapipeline**_    |Data flow Service                        |:heavy_check_mark: |
|machine learning| _**sagemaker**_   |SageMaker (domains, projects, notebooks)              |:question: |
|machine learning| _**forecast**_   |Forecast (datasets, predictors)              |:question: |

:heavy_check_mark: : fully supported

:white_check_mark: : partial support (not all details)

:question: coded but not tested(except for IAM rights/policy)
