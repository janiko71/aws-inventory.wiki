# Welcome to the _aws-inventory_ wiki!

This is a very **simple** wiki for my AWS inventory script. 

## History

This script may help some hackers trying (like me) to understand how AWS environments work, and to check the resources you have used and created. **AWS Config** does the same but is $#!* expensive.

First inspired from https://github.com/powerupcloud/AWSInventoryLambda but not forked because it has been too much modified. Then rewritten from scratch to be more pythonified, and then (in nov 2024) rewritten again from scratch to be more flexible and expandable.

## Testers needed and wanted!
If you can use aws-inventory by testing services that are not tested yet (for budget reasons ;), you're help will be much appreciated! Contact me if you can test supported or unsupported services. You can also send reports & bugs.

# What you need to know
This code is not designed to be bullet-proof. 
## ...and?
Take care when using cost explorer; even if all functions are read only (in AWS IAM), cost explorer is not free.
## Prerequisites
* This program needs Python 3.11 or newer. 
* AWS CLI must be installed and configured on the system you want to run aws-inventory. You SHOULD use a special account with minimal rights (= those in inventory*.json files). See below.
* Make sure that you have the latest boto3 version. Older versions may lead to signature error with the newest regions or to some malfunction. Further information here : 
  * http://docs.aws.amazon.com/general/latest/gr/signature-version-4.html.
* Install required Python packages:
  ```sh
  pip install -r requirements.txt
  ```  
## More about IAM?
By design, you SHOULD only use minimal rights; and the only ones you need. Good new: these rights are calculated from the JSON files where the ressources and services are described, so it should be as minimal as possible. But you need to do a couple of things for that:
1. Run ```create_policy_files.py```: it will create one (or more) JSON file containing the need permissions for the inventory. Due to limitations into AWS console, the legnth of one policy is limited, so if there are many, the file is splitted. By default, the policies files are in the ```output_policies``` directory.
2. Create user-owned policies into the AWS console (one policy for each file).
3. Attach these policies to the user you will use to run the script.
4. If needed, configure your AWS environnement where the inventory script will run. Generally, do ```aws configure``` to set the access key for the user you will use.

## How to use it
This script is intented to be executed from any python environment (and not only as a AWS lambda function as the original script). Once the AWS user is correctly configured, you can run the inventory as many times you need. 

```sh
python new_inventory_api.py [--policy-dir policies] [--with-meta] [--with-extra] [--with-empty]
```

### Arguments
* ```--policy-dir``` : Directory containing the IAM policy files (default: policies).
* ```--with-meta``` : Include metadata in the inventory.
* ```--with-extra``` : Include Availability Zones, Regions, and Account Attributes in the inventory.
* ```--with-empty``` : Include empty values in the inventory.