Install Simple Photo Site in Ruby on Rails use SQLite database ONTO an Amazon EC2 instance

Section 1 :-

•	Intro and Purpose
The purpose of this project is to deploy a photo sharing website called PHOTOSITE on Amazon Web Service EC2 using docker. Docker is used for creating packages for cross environments and to learn about how to deploy applications into the cloud and also how to use docker for deployments.

Youtube link:

Uploaded in two parts:

First Part Link : [Project_video_1part](https://youtu.be/Podg9Nm0kOI)

Second Part Link: [Project_video_2part](https://youtu.be/t-BgB9h0YUo)

•	About Docker :-
Initially, we read all the commands that are used for building the image, displaying the images and run the image. Later, we created id in the docker hub with my college email ID. Later, we also went through the details of how to install docker in local system as well as in AWS EC2. We also discussed about the issues that we encountered while working with docker. I wrote docker file and then docker-compose.yml files where I specified all the dependencies that are required to run the application. Then I build image and pushed it to docker hub by creating a repository. I installed docker in AWS ec2 ubuntu server and pulled the repository and ran the application.

Section 2 :- Demonstration of Application working

First of all, I gave the command for docker to build the image-
![](https://github.com/immdivyagupta/Photosite/blob/master/Projectr2images/1.JPG)

![](https://github.com/immdivyagupta/Photosite/blob/master/Projectr2images/2.JPG)

![](https://github.com/immdivyagupta/Photosite/blob/master/Projectr2images/3.JPG)

![](https://github.com/immdivyagupta/Photosite/blob/master/Projectr2images/4.JPG)

![](https://github.com/immdivyagupta/Photosite/blob/master/Projectr2images/5.JPG)

![](https://github.com/immdivyagupta/Photosite/blob/master/Projectr2images/6.JPG)

![](https://github.com/immdivyagupta/Photosite/blob/master/Projectr2images/7.JPG)

![](https://github.com/immdivyagupta/Photosite/blob/master/Projectr2images/8.png)

![](https://github.com/immdivyagupta/Photosite/blob/master/Projectr2images/9.PNG)

![](https://github.com/immdivyagupta/Photosite/blob/master/Projectr2images/10.png)

![](https://github.com/immdivyagupta/Photosite/blob/master/Projectr2images/11.PNG)

![](https://github.com/immdivyagupta/Photosite/blob/master/Projectr2images/12.JPG)

![](https://github.com/immdivyagupta/Photosite/blob/master/Projectr2images/13.JPG)

SECTION 3:- Discussion of anything NOT working

The application is working successfully.

SECTION 4:- YouTube URL: 

Uploaded in two parts:

First Part Link : [Project_video_1part](https://youtu.be/Podg9Nm0kOI)

Second Part Link: [Project_video_2part](https://youtu.be/t-BgB9h0YUo)

SECTION 5:- Special ISSUE 1 : what happens when an instance stops running
Answer- when you shut down, your data is lost hence we create image so that the data is not lost and can be retained for that instance.
![](https://github.com/immdivyagupta/Photosite/blob/master/Projectr2images/14.png)

SECTION 6:- Special ISSUE 2 :what happens when you reboot an instance and what can you do?
Answer- The solution to IP address changing is creating Elastic IPs. In EC2 we can create elastic IPs and allocate them to one instance. This way we can have the same IP even if the Instance stops or reboots.

![](https://github.com/immdivyagupta/Photosite/blob/master/Projectr2images/15.png)

![](https://github.com/immdivyagupta/Photosite/blob/master/Projectr2images/16.png)

![](https://github.com/immdivyagupta/Photosite/blob/master/Projectr2images/17.png)