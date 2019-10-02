Date: 16 Sept - 20 Sept,2019

# Project backlog

## S2.1 Docker: Study and Installation

### Docker Introduction
Docker is a tool designed to make it easier to create, deploy, and run applications by using containers.[1] Containers are used to package up our application with all libraries and other dependencies so that we can ship our application as one package.

The purpose of docker in our project is to make our applications setup easier, flexible and portable. We can test and deploy our coding easily. Also, we don't have to worry about which machine/Operating System we are using. We are using the 'macOS' machine for this project and we can set up any environments using Docker in our macOS.

### How Docker Works
Docker works like a virtual machine but we don't have to set up a whole virtual machine, instead only those individual components which application needs in order to operate. That's why docker is faster.
![Difference between Docker and VMs](https://github.com/milanashik/DataStreamingWithKafkaAndSpark/blob/master/screenshots/6.png)
_Src: https://www.docker.com/resources/what-container#/package_software_
### Installation
The following installation instructions are for macOS.

https://docs.docker.com/docker-for-mac/install/

_Date: Oct 01, 2019_
_For Ubuntu, follow these instructions:_

_https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04_

The instructions here are easy to follow and straight forward.
This installation includes Kubernetes' support as well. We will discuss more Kubernetes next week wiki.
 
### Suggestions
Installing Portainer will make us easy to manage containers. https://www.portainer.io/
```
docker run -d -p 9000:9000 --restart always -v /var/run/docker.sock:/var/run/docker.sock -v /data:/data --name my-portainer portainer/portainer
```
Refer this link https://www.portainer.io/installation/ for installaion.
### References
[1] https://opensource.com/resources/what-docker

Check this quick start of Confluent Kafka:
https://docs.confluent.io/current/quickstart/ce-docker-quickstart.html