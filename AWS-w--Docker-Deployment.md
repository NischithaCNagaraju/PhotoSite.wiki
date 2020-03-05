**Project R2 - Install Simple PhotoSite in Ruby on Rails use SQLite database ONTO an Amazon EC2 instance**

**Nischitha Chottanahalli Nagaraju**
**UID : zj2583**
**Course Number: CS651**

**Section 1: Introduction and Purpose**

This project is categorized into two steps. Initially, we implemented a Photosite web application built in Ruby on Rails using SQLite database. Later, we are deploying the same into an Amazon EC2 instance. This project uses the Model View Controller(MVC) pattern to implement various elements of the application. We are using the same application built in project 1 and it is deployed into the EC2 instance using Docker container.

Youtube URL :: https://youtu.be/hbqpNTBSD-8

The main purpose of this project is to 
* learn about creating an EC2 instance
* Installing Ubuntu as the platform for the instance
* Setup Docker container
* Setup ruby and rails on this ubuntu machine using docker container
* Deploy the same and run the PhotoSite application in a web browser.

**Section 2: Demonstration of Application working**

**Login to AWS Console. We can find EC2 option in the All services tab**
![image](https://user-images.githubusercontent.com/61173798/75943973-5895ec80-5e4b-11ea-89e5-e0ffe49df0db.png)

**Launch instance** 

![image](https://user-images.githubusercontent.com/61173798/75944030-80855000-5e4b-11ea-9ef1-002c019362b4.png)

**As conveyed, Launch an Ubuntu server 16.04 LTS (HVM) , SSD Volume type** 

![image](https://user-images.githubusercontent.com/61173798/75944065-9bf05b00-5e4b-11ea-8d07-267c81e12f51.png)


**Choose a Free tier instance type** 
![image](https://user-images.githubusercontent.com/61173798/75944101-aca0d100-5e4b-11ea-971b-8ca60848d8e3.png)


**Leave it to the default setting**

![image](https://user-images.githubusercontent.com/61173798/75948506-7e75be00-5e58-11ea-9d5d-460719472aba.png)

**Configure security group**
![image](https://user-images.githubusercontent.com/61173798/75948520-85043580-5e58-11ea-83de-a8371b43c3f4.png)




**Launch the ubuntu instance** 
![image](https://user-images.githubusercontent.com/61173798/75948551-9cdbb980-5e58-11ea-9d43-0c26bb89f74e.png)



**Create new key pair** 

![image](https://user-images.githubusercontent.com/61173798/75948569-aebd5c80-5e58-11ea-9dd2-29b8c4b930d0.png)


**Instance is running** 



![image](https://user-images.githubusercontent.com/61173798/75948641-df04fb00-5e58-11ea-8b84-f950a886f062.png)





**Instance details** 
![image](https://user-images.githubusercontent.com/61173798/75948687-f7751580-5e58-11ea-8111-80921afff35f.png)



**SSH to Amazon EC2 from your local machine.** 
![image](https://user-images.githubusercontent.com/61173798/75948717-05c33180-5e59-11ea-97e6-6656b6a059ea.png)


**Set Docker in EC2 instance** 
![image](https://user-images.githubusercontent.com/61173798/75948743-12478a00-5e59-11ea-999d-b940a59aeae4.png)


**Docker version** 

ubuntu@ip-172-31-44-16:~/project$ sudo docker -v
Docker version 19.03.6, build 369ce74a3c

**Docker info** 

ubuntu@ip-172-31-44-16:~/project$ sudo docker info 
Client:
 Debug Mode: false

Server:
 Containers: 0
  Running: 0
  Paused: 0
  Stopped: 0
 Images: 0
 Server Version: 19.03.6
 Storage Driver: overlay2
  Backing Filesystem: extfs
  Supports d_type: true
  Native Overlay Diff: true
 Logging Driver: json-file
 Cgroup Driver: cgroupfs
 Plugins:
  Volume: local
  Network: bridge host ipvlan macvlan null overlay
  Log: awslogs fluentd gcplogs gelf journald json-file local logentries splunk syslog
 Swarm: inactive
 Runtimes: runc
 Default Runtime: runc
 Init Binary: docker-init
 containerd version: 7ad184331fa3e55e52b890ea95e65ba581ae3429
 runc version: dc9208a3303feef5b3839f4323d9beb36df0a9dd
 init version: fec3683
 Security Options:
  apparmor
  seccomp
   Profile: default
 Kernel Version: 4.4.0-1101-aws
 Operating System: Ubuntu 16.04.6 LTS
 OSType: linux
 Architecture: x86_64
 CPUs: 1
 Total Memory: 990.6MiB
 Name: ip-172-31-44-16
 ID: PDAY:B3UB:IBX3:ZNL3:ICBR:VYVV:L64E:2QPK:IWWA:NYNT:3OC7:Y6U2
 Docker Root Dir: /var/lib/docker
 Debug Mode: false
 Registry: https://index.docker.io/v1/
 Labels:
 Experimental: false
 Insecure Registries:
  127.0.0.0/8
 Live Restore Enabled: false

WARNING: No swap limit support
ubuntu@ip-172-31-44-16:~/project$ 


Transfer file from local machine to Amazon EC2  using SCP command 

sudo scp -r -i nischitha.pem PhotoSite.zip ubuntu@ec2-54-146-174-75.compute-1.amazonaws.com:project

ECDSA key fingerprint is SHA256:j+dqsMw5MzjfG1D6RaHMSOgcfCd4vo6H1TKOSsl8dEY.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'ec2-54-146-174-75.compute-1.amazonaws.com,54.146.174.75' (ECDSA) to the list of known hosts.
PhotoSite.zip                                                                                                 99%   29MB 412.2KB/s   01:12    
Build Docker container. 

**Docker file** 
![image](https://user-images.githubusercontent.com/61173798/75948762-255a5a00-5e59-11ea-8444-67086c5bb267.png)



sudo docker build -t photo-suite .

![image](https://user-images.githubusercontent.com/61173798/75948794-3b681a80-5e59-11ea-825a-824e56a77c32.png)

Deploy the photo site application 


**Photo site Website  :: Main Index page** 


![image](https://user-images.githubusercontent.com/61173798/75948902-871ac400-5e59-11ea-84c3-c2f8ecdc51bb.png)

![image](https://user-images.githubusercontent.com/61173798/75948922-93068600-5e59-11ea-9041-1b0af903b044.png)

![image](https://user-images.githubusercontent.com/61173798/75948943-a0237500-5e59-11ea-970d-3e2d1e6e4322.png)

**Section 3: Discussion of anything not working**

All the requirements of the project R2 are working completely. Project R1 is working successfully and instance has been created in Amazon EC2 and application is deployed into the instance and running successfully using docker container. 

**Section 4: Youtube URL**

https://youtu.be/hbqpNTBSD-8


**Section 5 : **
**Special Issue 1 : What happens when an instance stops running?**

**When the instance in AWS EC2 is stopped, all the data present in the instance will be destroyed or not accessible. So we need to freeze the instance. This can be done by following steps** 

Select the instance which needs to be freezed. Create the image of the instance . 
![image](https://user-images.githubusercontent.com/61173798/75949014-dd880280-5e59-11ea-8bc8-03fbad9b096e.png)


After we create the image of the instance, a new AMI will be created and also a new snapshot will be created.

![image](https://user-images.githubusercontent.com/61173798/75949050-ee387880-5e59-11ea-9801-b401c471bd16.png)
![image](https://user-images.githubusercontent.com/61173798/75949066-f7294a00-5e59-11ea-8dd3-41dff4237824.png)


Stop the instance and Detach the existing volume with the instance. 
Now go to the snapshots, and In the actions tab: create volume by given name , select the region as instance region. 

![image](https://user-images.githubusercontent.com/61173798/75949079-04463900-5e5a-11ea-9a90-e3fa806d53e7.png)


Delete the old volume which was previously attached to the instance we stopped. 
Attach the newly created volume to the instance. 
Select the Instance ID and device same as that of our instance and click attach. 

![image](https://user-images.githubusercontent.com/61173798/75949095-11fbbe80-5e5a-11ea-89d1-1fb8e39cdecf.png)


Now start the instance again.
Run the Photo site application. Now we are running the application using the backup data which we created. 

Cost of this operation is based on the Storage size and the frequency of usage. 

**Section 6: **
**Special Issue 2: What happens when you reboot an instance and what can you do?**

If we stop and start an instance in AWS EC2, the IP address of the instance is changed. So, if we need to connect from a local machine, we need to ssh using a new IP address. We can revert this behavior by using Elastic IP. Elastic IP allows the user to create an IP and associate with the instance. Once the IP is associated, it doesn’t change when we reboot the instance. 

Charges for Elastic IPs 
![image](https://user-images.githubusercontent.com/61173798/75949118-2049da80-5e5a-11ea-85c7-8c7ee91f978a.png)


Create an Elastic IP 

![image](https://user-images.githubusercontent.com/61173798/75949146-322b7d80-5e5a-11ea-847d-5632f46a201a.png)


Allocate Elastic IP Address 

![image](https://user-images.githubusercontent.com/61173798/75949167-43748a00-5e5a-11ea-99e2-1016bee65183.png)


Associate instance with IP 
![image](https://user-images.githubusercontent.com/61173798/75949185-54250000-5e5a-11ea-9fd1-4851607235ac.png)

New Elastic IP is associated with the instance 

![image](https://user-images.githubusercontent.com/61173798/75949213-63a44900-5e5a-11ea-8a12-9e8b37c796b8.png)

