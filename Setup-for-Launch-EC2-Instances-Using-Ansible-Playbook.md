Welcome to the gittestrepo wiki!


Goal : Launch the ec2 through ansible playbook
Requirement : liux sysmtem, ansible package, AWS CLI access all in same machine
Environment : Here running the linux box in aws console

# First have to install ansible on linux machine

I have followed this document : 

https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-ansible-on-ubuntu-20-04

![image](https://github.com/annamalairajendiran/gittestrepo/assets/137822149/77736605-4366-46a1-90ad-9d8206cbf530)

![image](https://github.com/annamalairajendiran/gittestrepo/assets/137822149/a86cd586-0f79-4252-b03d-78a071aa2d89)

Now trying to execute the ansible playbook of launching instance:

Getting the following error:

ubuntu@ip-172-31-4-73:~$ ansible-playbook ec2.yml
[WARNING]: provided hosts list is empty, only localhost is available. Note that the implicit localhost does not match 'all'

PLAY [localhost] **********************************************************************************************************************

TASK [Create EC2 instance] ************************************************************************************************************
fatal: [localhost]: FAILED! => {"changed": false, "msg": "Failed to import the required Python library (botocore and boto3) on ip-172-31-4-73's Python /usr/bin/python3. Please read the module documentation and install it in the appropriate location. If the required library is installed, but Ansible is using the wrong Python interpreter, please consult the documentation on ansible_python_interpreter"}

PLAY RECAP ****************************************************************************************************************************
localhost                  : ok=0    changed=0    unreachable=0    failed=1    skipped=0    rescued=0    ignored=0

ubuntu@ip-172-31-4-73:~$

-----------------------------------------------------------------------

For fixing the above error i have followed the below page 👍 
https://stackoverflow.com/questions/65001128/failed-to-import-the-required-python-library-botocore-or-boto3

![image](https://github.com/annamalairajendiran/gittestrepo/assets/137822149/b26a353e-1cac-4b84-8c90-d38cd68018ff)


Now trying to exeute getting the same error : 

![image](https://github.com/annamalairajendiran/gittestrepo/assets/137822149/3d7310a1-3c5a-4805-8125-6a87bfca8cb4)


Now trouble shoot with below commands

 pip install botocore boto3


![image](https://github.com/annamalairajendiran/gittestrepo/assets/137822149/f6ed8cdc-324b-4daa-9cd8-e88b3a2b2ee3)

Going to execute the command againg

![image](https://github.com/annamalairajendiran/gittestrepo/assets/137822149/f9c2f70b-1eea-4bb6-8b2a-7d5085505180)


The issue is becuase of not configure the aws cli now going to do the same.

for that following the below task document : 

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-version.html

![image](https://github.com/annamalairajendiran/gittestrepo/assets/137822149/d94997c6-f780-4990-819c-763323e679fc)


![image](https://github.com/annamalairajendiran/gittestrepo/assets/137822149/a46c4c38-1c0f-4374-919f-64b194644568)


![image](https://github.com/annamalairajendiran/gittestrepo/assets/137822149/f3b65714-22b8-4f73-9fb5-ac716bdee51b)


Ater done with that configuration now getting the error related to the AWS CLI configuration

goto aws --> search and select the users --> goto security credential --> access keys --> create access key --> command line interface ---> then create access key 

to configure the aws cli login to the linux box

![image](https://github.com/annamalairajendiran/gittestrepo/assets/137822149/5a5e2d22-7971-44e0-94b0-2c40c5c4a32b)



Now trying to execute the ansible commands:


Now the play book executed successfully.
![image](https://github.com/annamalairajendiran/gittestrepo/assets/137822149/16c55c58-792b-4e0a-8928-4ae5219f766b)



Here i have the ansible scipt just going to execute directly in linux box let us see.
