
Follow the steps to configure the server in Amazon AWS

We have selected EC2 server to our project crypto currency analysis

# Step 1: Choose an Amazon Machine Image (AMI)
In this step you have select a image for server , we have selected Ubuntu 16.0
![](https://github.com/juliopaulo/cryptocurrency-analysis/blob/develop/src/main/resources/images/step_1.PNG)

# Step 2

![](https://github.com/juliopaulo/cryptocurrency-analysis/blob/develop/src/main/resources/images/step_2.PNG)

# Step 3

![](https://github.com/juliopaulo/cryptocurrency-analysis/blob/develop/src/main/resources/images/step_7.PNG)

Finally you make click in "Launch" button , it will ask to .pem file , we have created a new .pem file.

# How convert .pem file to .ppk file using putty key generator

Once you downloaded the .pem file in your local machine, you must convert it to .ppk private key, it is done using "putty key generator".

We use putty key generator to convert .pem file to .ppk

![](https://github.com/juliopaulo/cryptocurrency-analysis/blob/develop/src/main/resources/images/putty_gen_1.PNG)

Once the .pem file is imported you have save private key, it will save a .ppk file

![](https://github.com/juliopaulo/cryptocurrency-analysis/blob/develop/src/main/resources/images/putty_gen_2.PNG)

# How connect to server with putty

First step, to create a profile with IP 35.162.70.165 on 22 port

![](https://github.com/juliopaulo/cryptocurrency-analysis/blob/develop/src/main/resources/images/connect_server_1.PNG)

Second step, load the .ppk file created previously. 

![](https://github.com/juliopaulo/cryptocurrency-analysis/blob/develop/src/main/resources/images/connect_server_2.PNG)

Finally when you connect login with ubuntu user, That is all 

