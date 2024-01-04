Ansbile play book command 

`

- hosts: localhost
  gather_facts: no
  tasks:
    - name: Create EC2 instance
      ec2_instance:
        image:
          id: ami-0fc5d935ebf8bc3bc  # Replace with your AMI ID
        instance_type: t2.micro
        key_name: jumphost_1
        security_group: sg-098a3d029ecd6d6a3
        tags:
          Name: MyEC2Instance
      register: ec2

    - debug:
        var: ec2

`

This Ansible playbook is designed to create an EC2 instance on AWS using the `ec2_instance` module. Here's a breakdown of each component:

### Playbook Overview:
- **Objective:** To provision an EC2 instance on AWS.
- **Hosts:** The playbook is targeting the localhost, indicating that the tasks will run on the local machine where Ansible is executed (`localhost`).
- **gather_facts:** This is set to `no`, indicating that Ansible won't collect facts (system information) from the local machine before executing tasks.

### Tasks Explanation:

#### Task 1: Create EC2 Instance
- **Description (`name`):** "Create EC2 instance"
- **Module Used:** `ec2_instance`
- **Parameters:**
  - `image`: Specifies the Amazon Machine Image (AMI) to use. The placeholder `ami-0fc5d935ebf8bc3bc` should be replaced with the actual AMI ID desired for the EC2 instance.
  - `instance_type`: Defines the instance type as `t2.micro`, specifying the machine size.
  - `key_name`: Specifies the name of the key pair (`jumphost_1`) for SSH access to the instance.
  - `security_group`: Defines the security group ID (`sg-098a3d029ecd6d6a3`) associated with the instance.
  - `tags`: Adds a tag to the EC2 instance with the name "MyEC2Instance".

#### Task 2: Debug Information
- **Description (`name`):** Not explicitly provided.
- **Module Used:** `debug`
- **Parameters:**
  - `var`: Displays debug information related to the `ec2` variable, which is registered from the previous task.

### Register Variable (`ec2`):
- **Purpose:** The `register: ec2` line captures the output of the `ec2_instance` task into a variable named `ec2`.
- **Usage:** The `ec2` variable holds the information returned by AWS after attempting to create the EC2 instance. This includes details like instance ID, public IP, etc.

### Execution Flow:
1. The playbook runs locally (`localhost`).
2. It attempts to create an EC2 instance on AWS with the specified parameters using the `ec2_instance` module.
3. The output of this task, containing information about the created instance, is captured in the `ec2` variable.
4. The `debug` task then displays the contents of the `ec2` variable for further examination, allowing you to inspect the details of the created EC2 instance.

This playbook provides a foundation to create an EC2 instance using Ansible. You can modify the parameters within the playbook to match your specific AWS setup and requirements.