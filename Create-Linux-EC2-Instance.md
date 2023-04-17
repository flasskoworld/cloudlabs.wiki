Create Linux EC2 Instance

- Launch A Linux VM
- Connect/SSH to Machine from Local (Laptop)
    - key-pair
    - security group
- Install Httpd
- Clean up resources

First, I open up the AWS Management Console and head to the EC2 Dashboard.

Then I create a key pair for the lab.

![DD222A01-3252-4197-AD30-57ED18D15702](https://user-images.githubusercontent.com/89933371/232585513-fa9c8446-7042-415f-806b-4cb25f2f6f8d.jpeg)


After that, I create a security group for the instance that allows SSH and HTTP, and allow myself to access it from my local machine as well as the internet.

![6E46656C-9CC1-4718-8CF0-80816E920FDA](https://user-images.githubusercontent.com/89933371/232585644-84de1473-5a71-4728-b62f-a0813fb347d9.jpeg)


Then I created the Instance

![580B8BE1-5EA3-408E-9D32-33310070EB25](https://user-images.githubusercontent.com/89933371/232585720-0c15d805-ad04-4ddd-a986-c2772368c18c.jpeg)


Now, it’s time to connect 

![AAD9D949-F3B7-4D71-BCDF-E2EC1D26F446](https://user-images.githubusercontent.com/89933371/232585736-f3d48a96-425a-4733-aec3-102bce6c6e4e.jpeg)


I run terminal and connect to the instance using SSH and also install httpd

![C111F324-C70B-40D7-A3A3-2997541082ED](https://user-images.githubusercontent.com/89933371/232585778-22e02dc2-4412-4eb2-9e2b-db14bee66e32.jpeg)


It looks like it’s connected and running so now I check it in the browser.
![A89956D2-E689-4F4F-8CBB-E3215E7C304D](https://user-images.githubusercontent.com/89933371/232584824-db4433a3-8b59-49a5-8688-92dd29437ff4.jpeg)

Looks like we are good to go! I clean up resources by terminating the instance and making sure the key pair and security group is deleted as well
