This script is intented to be executed from any python environment (and not only as a AWS lambda function as the original script). Once the AWS user is correctly configured, you can run the inventory as many times you need. For now, all inventories are executed, so this script may be a little long. By default, all known services are inventoried. 

```sh
$ python ./new_inventory_api.py [--policy-dir policies] [--with-meta] [--with-extra] [--with-empty]
```

## Arguments
* ```--policy-dir``` : Directory containing the IAM policy files (default: policies).
* ```--with-meta``` : Include metadata in the inventory.
* ```--with-extra``` : Include Availability Zones, Regions, and Account Attributes in the inventory.
* ```--with-empty``` : Include empty values in the inventory.

## Logs information
A log file is created and updated during execution. Don't forget that the script use multi-threading, so the information may not be in logical order (a API call may not be followed immediately by the end of the call): information is writing in chronological order. 

## AWS IAM rights
Don't forget to execute the script with appropriate IAM permissions, that means your user has all the rights described in the policy files you need to create with the ```create_policy.py script```

## Feature to add
If you have multiple profiles in your AWS CLI configuration file (in `[HOME]\.aws\credentials`), you can choose which one to use. By default, it's... default. The script will stop in case of non-existent profile.

```sh
$ python ./new_inventory_api.py --profile toto
```

If you want to execute this script within multiple AWS accounts, you should use AWS roles.

## With lambda?
To come. Or not.