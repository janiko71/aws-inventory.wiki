# YAML File Structure

## Overview
The YAML file `inventory_local_compute.yaml` organizes AWS resources for inventory purposes. The structure uses 4 spaces for indentation.

## Structure

### Root Level
The first level of the file is the resource name.

#### Keys at the Resource Level
- `region_type`: The type of region where the service is available (`local` or `global`).
- `boto_resource_name`: The name of the boto3 resource to use to interact with the service. This is generally the name of the service in the AWS SDK, but it may differ.
- `category`: A name to group the resource in the final inventory. Examples include `Compute` for `ec2`, `Storage` for `efs`, `fsx`, `glacier`, etc.

### Inventory Nodes
`inventory_nodes` is a list of functions to call to get the inventory of the service. Most of the time, there will be only one function to call, but more can be added if needed.

#### Node Level
The first level of the node is the resource name (e.g., `Buckets`, `Topics`, `Attributes...`).

##### Keys at the Node Level
- `permissions`: The list of permissions needed to call the function.
- `function`: The function to call to get the inventory of the resource.

### Details Functions
One or more detail functions can be called to get more details about the items returned by the inventory function. Each detail function is a dictionary with the following keys:

#### Detail Level
The first node is the object type (the key used to access the object in the response).

##### Keys at the Detail Level
- `permissions`: The list of permissions needed to call the function.
- `item_search_id`: The key in the item to use as an identifier for the detailed inventory functions.
- `detail_function`: The function to call to get the detailed inventory.
- `detail_param`: The parameter to use to call the detailed inventory functions.

## Example

```yaml
apprunner:
    region_type: local
    boto_resource_name: apprunner
    category: Compute
    inventory_nodes:
        Services:
            permissions: ListServices
            function: list_services
            details:
                Service:
                    permissions: DescribeService
                    item_search_id: ServiceArn
                    detail_function: describe_service
                    detail_param: ServiceArn

autoscaling:
    region_type: local
    boto_resource_name: autoscaling
    category: Compute
    inventory_nodes:
        AutoScalingGroups:
            permissions: DescribeAutoScalingGroups
            function: describe_auto_scaling_groups
        LaunchConfigurations:
            permissions: DescribeLaunchConfigurations
            function: describe_launch_configurations

batch:
    region_type: local
    boto_resource_name: batch
    category: Compute
    inventory_nodes:
        JobQueues:
            permissions: DescribeJobQueues
            function: describe_job_queues
        JobDefinitions:
            permissions: DescribeJobDefinitions
            function: describe_job_definitions

# ... other resources follow the same structure ...