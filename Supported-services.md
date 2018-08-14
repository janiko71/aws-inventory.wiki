The supported AWS services are (at least in the development branch) :

<small>

| Service Name        | Comments                         | Tested      |
| ------------------- | -------------------------------- | -----------:|
| **s3**              |Simple cloud Storage Service      |ok tested    |
| **ec2**             |Elastic Compute Cloud             |ok tested    |
| **vpc**             |Virtual Private Cloud, within ec2 |ok tested    |
| **network**         |interfaces within ec2             |ok tested    |
| **ebs**             |Elastic Block Store within ec2    |ok tested    |
| **lambda**          |Serverless functions              |ok tested    |
| **lightsail**       |with ip                           |not ok for LB|
| **efs**             |Elastic File System               |ok tested    |
| **glacier**         |Cold storage                      |ok tested    |
| **rds**             |Relational Database Service       |ok tested    |
| ce                  |Cost Explorer                     |Still experimental|
| **kms**             |Key Management Service            |ok tested    |
| **dynamodb**        |NoSQL database                    |ok tested    |
| **apigateway**      |                                  |ok tested    |
| **ecs**             |Elastic Container Service         |ok for tasks and clusters, not for services|
| **elasticbeanstalk**|                                  |ok tested    |
| **clouddirectory**  |                                  |not tested   |
| **codestar**        |                                  |not tested   |
| **alexa**           |Alexa for business                |not tested   |
| **workmail**        |                                  |not tested   |
| **neptune**         |/!\ instances are listed in RDS   |ok tested    |
| **acm**             |Certificate manager               |not tested   |
| **acm-pca**         |Private Certificate Authority     |not tested   |
| **autoscaling**     |Autoscaling plans                 |ok tested    |
| **cloudformation**  |                                  |ok tested    |
| **cloudtrail**      |                                  |ok tested    |
| **cloudwatch**      |                                  |ok tested    |
| **eks**             |Elastic Container Service for Kubernetes |ok tested|

</small>