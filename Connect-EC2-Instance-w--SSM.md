-Launch A Linux Virtual Machine - AWS CloudFormation

-Install SSM Agent 

-IAM Role for Session Manager - AWS CF

-Clean up resources



**YAML Template**
(https://github.com/diatmpravin/The-Cloud-Advisory/raw/master/Cloudformation/ec2/basic-amazon-ec2-instance-ssm.yaml)

(You may have to replace the VPC & Subnet ID with your own)

First, we will create a keypair for the lab

Then, we will upload our template to the stack creator in AWS CloudFormation. 

![49B5B252-CECC-4DF3-905E-6D858D9B6074](https://user-images.githubusercontent.com/89933371/233191947-a3644445-fe16-4045-92ca-e1de6cb23f2f.jpeg)


After that, we will connect with SSM (Session Manager)

If you don’t have SSM installed you can do that [[here](https://docs.aws.amazon.com/systems-manager/latest/userguide/ssm-agent.html)](https://docs.aws.amazon.com/systems-manager/latest/userguide/ssm-agent.html)

![D076805E-D856-4683-88A0-B1A2A7B37D88](https://user-images.githubusercontent.com/89933371/233192044-25ec15ec-c2c5-4105-a734-5ee57f81f789.jpeg)


Once connected, we will run `sudo yum update -y` to make sure everything is good to go. 
![FB64BF4A-1361-44D1-B1F0-E2EDB61D1762](https://user-images.githubusercontent.com/89933371/233192110-b3ca9b87-6a23-4597-bce2-f28adbabd2ff.jpeg)


Now that this is completed we will clean up our resources!