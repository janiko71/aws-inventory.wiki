The supported AWS services are (at least in the development branch) :

| Service Name          | Comments                                | Tested           |
| --------------------- | --------------------------------------- |:----------------:|
| _**s3**_              |Simple cloud Storage Service             |:heavy_check_mark:    |
| _**ec2**_             |Elastic Compute Cloud                    |:heavy_check_mark:    |
| _**vpc**_             |Virtual Private Cloud, within ec2        |:heavy_check_mark:    |
| _**network**_         |interfaces within ec2                    |:heavy_check_mark:    |
| _**ebs**_             |Elastic Block Store within ec2           |:heavy_check_mark:    |
| _**lambda**_          |Serverless functions                     |:heavy_check_mark:    |
| _**lightsail**_       |with ip                                  |:x: for LB|
| _**efs**_             |Elastic File System                      |:heavy_check_mark:    |
| _**glacier**_         |Cold storage                             |:heavy_check_mark:    |
| _**rds**_             |Relational Database Service              |:heavy_check_mark:    |
| _ce_                  |Cost Explorer                            |Still experimental|
| _**kms**_             |Key Management Service                   |:heavy_check_mark:    |
| _**dynamodb**_        |NoSQL database                           |:heavy_check_mark:    |
| _**apigateway**_      |API service (network)                    |:heavy_check_mark:    |
| _**ecs**_             |Elastic Container Service                |:x: services|
| _**elasticbeanstalk**_|Web Applications deployment              |:heavy_check_mark:    |
| _**clouddirectory**_  |Directory services                       |:question:   |
| _**codestar**_        |Software development activities          |:question:   |
| _**alexa**_           |Alexa for business                       |:question:   |
| _**workmail**_        |Business mail                            |:question:   |
| _**neptune**_         |:exclamation: instances are listed in RDS   |:heavy_check_mark:    |
| _**acm**_             |Certificate manager                      |:question:   |
| _**acm-pca**_         |Private Certificate Authority            |:question:   |
| _**autoscaling**_     |Autoscaling plans                        |:heavy_check_mark:    |
| _**cloudformation**_  |Infrastructure resources describing      |:heavy_check_mark:    |
| _**cloudtrail**_      |Logging/auditing                         |:heavy_check_mark:    |
| _**cloudwatch**_      |Monitoring services                      |:heavy_check_mark:    |
| _**eks**_             |Elastic Container Service for Kubernetes |:heavy_check_mark: |
| _**batch**_           |Batch jobs service                       |:heavy_check_mark: |
| _**route53**_         |DNS Services (+ route53domains=          |:white_check_mark: |
| _**cloudfront**_      |content delivery network                 |:white_check_mark: |
| _**secrets**_         |Secrets Manager                          |:heavy_check_mark: |
| _**hsm**_             |CloudHSM (clusters, hsms, luna clients)  |:question:         |
| _**elasticache**_     |Memcached/redis service                  |:heavy_check_mark: |
| _**redshift**_        |Data warehouse service                   |:heavy_check_mark: |
| _**storagegateway**_  |Connecting service for storage           |:heavy_check_mark: |
| _**sqs**_             |Simple Queue Service                     |:heavy_check_mark: |
| _**sns**_             |Simple Notification Service              |:heavy_check_mark: |
| _**es**_              |Elasticsearch Service                    |:heavy_check_mark: |
| _**cloudsearch**_     |CLoudsearch Service                      |:heavy_check_mark: |
| _**datapipeline**_    |Data flow Service                        |:heavy_check_mark: |

:heavy_check_mark: : fully supported

:white_check_mark: : partial support (not all details)

:question: coded but not tested(except for IAM rights/policy)
