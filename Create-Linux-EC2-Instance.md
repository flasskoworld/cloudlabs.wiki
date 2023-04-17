Create Linux EC2 Instance

- Launch A Linux VM
- Connect/SSH to Machine from Local (Laptop)
    - key-pair
    - security group
- Install Httpd
- Clean up resources

First, I open up the AWS Management Console and head to the EC2 Dashboard.

Then I create a key pair for the lab.

![DD222A01-3252-4197-AD30-57ED18D15702.jpeg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ca548def-4b1f-4f22-a683-910fb9c8461b/DD222A01-3252-4197-AD30-57ED18D15702.jpeg)

After that, I create a security group for the instance that allows SSH and HTTP, and allow myself to access it from my local machine as well as the internet.

![6E46656C-9CC1-4718-8CF0-80816E920FDA.jpeg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2efe346a-2bad-44a8-8699-c27513854a2f/6E46656C-9CC1-4718-8CF0-80816E920FDA.jpeg)

Then I created the Instance

![580B8BE1-5EA3-408E-9D32-33310070EB25.jpeg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b1ee417b-df03-4c03-a9f1-6a9471394cb2/580B8BE1-5EA3-408E-9D32-33310070EB25.jpeg)

Now, it’s time to connect 

![AAD9D949-F3B7-4D71-BCDF-E2EC1D26F446.jpeg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b173502d-127c-4296-82d5-9a8e22074151/AAD9D949-F3B7-4D71-BCDF-E2EC1D26F446.jpeg)

I run terminal and connect to the instance using SSH and also install httpd

![C111F324-C70B-40D7-A3A3-2997541082ED.jpeg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b79efd92-f051-4fde-9328-d07a1b26d07a/C111F324-C70B-40D7-A3A3-2997541082ED.jpeg)

It looks like it’s connected and running so now I check it in the browser.
![A89956D2-E689-4F4F-8CBB-E3215E7C304D](https://user-images.githubusercontent.com/89933371/232584824-db4433a3-8b59-49a5-8688-92dd29437ff4.jpeg)

Looks like we are good to go! I clean up resources by terminating the instance and making sure the key pair and security group is deleted as well
