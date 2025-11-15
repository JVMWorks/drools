Drools Workbench and KIE Server - Docker images
===============================================

JBoss Drools Workbench [Docker](http://docker.io/) images.

This module provides the community Drools Workbench and KIE Server images.                  

Drools Workbench
================

There are two available images:                

**Drools Workbench**

It's the base Docker image for Drools Workbench. It's purpose is to be used as base for extending and creating your own images that uses Drools Workbench.                      
 
**Drools Workbench showcase**

It inherits from Drools Workbench image and provides a **ready to run Docker image for Drools Workbench**.                 
It provides some custom configurations and default users and roles to try and test the workbench.             

Note: Start kie-server first before starting drools-wb, so that drools-wb can auto-detect kie-server on its startup and connect to it for delpoyment of authored Business Rules.
```ps
# To deploy drools workbench with sample data for demo
cd ./drools-6.5.0.Final-1/drools-wb/showcase

# Build image from Dockerfile
docker build -t drools-wb-showcase:6.5.0 .

# Launch container from the image by the name `drools-wb-demo650` for easy reference in docker desktop for windows
docker run  --name drools-wb-demo650 -d -p 8080:8080 -p 8001:8001 drools-wb-showcase:6.5.0

# Hit the URL `http://localhost:8080/drools-wb` in your browser for demo 
user/pwd = admin/admin
```
Refer https://github.com/JVMWorks/drools/tree/6.5.0.Final-1/drools-wb/showcase#usage for more.


KIE Server
==========

KIE Server provides an standalone Drools execution environment to execute your Drools rules.                        

There are two available images:                

**KIE Server**

It's the base Docker image for KIE Server. It's purpose is to be used as base for extending and creating your own images that uses KIE Server runtime environment.                      
 
**KIE Server showcase**

It inherits from KIE Server Workbench image and provides a **ready to run Docker image for KIE Server**.                 
It provides a default users and role to try and test the KIE server.             

```ps
# To deploy drools workbench with sample data for demo
cd ./drools-6.5.0.Final-1/drools-server/showcase

# Build image from Dockerfile
docker build -t drools-server-showcase:6.5.0 .

# Launch container from the image by the name `drools-wb-demo650` for easy reference in docker desktop for windows
docker run  --name kie-server-demo650 -d -p 8180:8080 --link drools-wb-demo650:kie_wb drools-server-showcase:6.5.0

# Hit the URL `http://localhost:8080/drools-server` in your browser for demo 
user/pwd = admin/admin
```
Refer https://github.com/JVMWorks/drools/blob/6.5.0.Final-1/kie-server/showcase/README.md#usage for more.
