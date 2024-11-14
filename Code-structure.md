

## inventory_handling

The provided code is part of an AWS inventory script designed to perform an inventory of AWS resources across multiple regions using multithreading. The script imports various modules, including `threading` for threading capabilities, `boto3` for AWS SDK interactions, and several utility modules for logging, JSON handling, and more. The script also defines global variables to store results, progress counters, and configuration settings.

The `InventoryThread` class extends the `threading.Thread` class to perform inventory tasks in parallel. It initializes with parameters such as category, region name, resource type, boto resource name, node details, key, and a progress callback function. The `run` method of this class calls the `inventory_handling` function to handle the inventory process for a specified AWS resource and region.

The `inventory_handling` function is the core of the script, responsible for managing the inventory process. It logs the start and end of the inventory process, handles specific exceptions for EC2 resources, and supports threading. The function iterates over the `node_details` to make API calls for each resource, handles exceptions, and constructs the inventory results. It also reports progress through the provided callback function.

The `detail_handling` function processes the details of inventory items by calling specified detail functions on the client. It iterates over the inventory items and retrieves additional details as specified in the `node_details`.

The `resource_inventory` function collects resource inventory for a specified AWS resource and region, updating progress and managing threads for concurrent execution. It initializes threads for each sub-task and adds them to a thread list.

The `list_used_resources` function orchestrates the overall inventory process. It retrieves all AWS regions, initializes the progress bar, manages threads using `ThreadPoolExecutor`, and logs the execution time and results. It also writes the results to a JSON file and returns the inventory results.

The script's main function handles command-line arguments, finds policy files, converts YAML policy files to JSON, and calls the `list_used_resources` function to perform the inventory and list used resources. The script is designed to be run with appropriate command-line arguments to perform the inventory, making it a comprehensive tool for AWS resource inventory management.