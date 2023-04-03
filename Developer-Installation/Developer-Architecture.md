# Architecture

## Table of contents

* [Introduction](#introduction)
* [Security considerations](#security-considerations)
* [Install Docker and Docker Compose](#install-docker-and-docker-compose)
    * [Running Docker on local environment](#running-docker-on-local-environment)
    * [Running Docker on remote cloud](#running-docker-on-remote-cloud)
    * [Installation Docker offline](#installation-docker-offline)
* [Install CfL distribution](#install-cfl-distribution)
* [Download the distribution files](#download-the-distribution-files)
    * [Docker compose file](#docker-compose-file)
    * [Docker image file](#docker-image-file)
    * [Environment variable - configuration](#environment-variable-configuration)
    * [To run distribution with RDS](#to-run-distribution-with-rds)
    * [Set up distribution](#set-up-distribution)
    * [Run in development mode](#run-in-development-mode)
* [Stop the CfL distribution](#stop-the-cfl-distribution)
* [Backup the distribution data](#backup-the-distribution-data)
* [Update the distribution data](#update-the-distribution-data)
* [Delete the distribution data](#delete-the-distribution-data)
* [Login into server container](#login-into-server-container)
* [Manage the docker containers](#manage-the-docker-containers)
* [Configure Message Deliveries Job](#configure-message-deliveries-job)
* [Sources](#sources)

## Introduction

The Connect for Life™ application is build on top of the OpenMRS open source framework. The framework is build using JAVA and OSGI technology and is comprised of a core system and a series of additional modules that can be dynamically plugged into the platform. Each of these modules offers a technical or a functional service that can be leveraged in the context of Connect for Life™.

Modules have their own functional context with clear boundaries. It means that all the logic needed in the functional context covered by the module is encapsulated inside it.  Technically, the modules are built as OSGI bundles on top of the core platform. Thanks to the OSGI technology these modules can be hot plugged into the platform.

Services available are exposed as OSGI services, however an Event-Driven communication is also foreseen to enable decoupled communication between the different modules.  A simple and intuitive event-driven mechanism is available from the OpenMRS core platform.  Modules can publish an event when a certain condition is met and any modules can subscribe to this event and execute the appropriate action. 
The sender of the Event is not aware who subscribes and what action will be triggered upon receiving this event.
To summarize, communication between the different modules can be done using:
-	Direct OSGI Service Call (High coupling)
-	Publish and Subscribe to OpenMRS specific events (Low coupling)

## Architectural Goals & Constraints

This section describes the main architectural goals and constraints related to the Connect for Life™ application and its implementation. 
It is based on the functional and non-functional requirements available for Connect for Life™ as well as potential constraints imposed by the environment in which the software must operate. 
These goals and constraints will shape our architectural decisions to ensure that the Connect for Life™ solution will meet the needs of the Product Owner and the users. 

### Goals

#### Security

Special attention must be given on securing access to the application and to the infrastructure hosting the application. Role based access rules need to be defined and enforced for each type of actor interacting with the system.  This includes IVR, web, phone app, B2B services, and any other channel through which Connect for Life™ services can be consumed. 

#### OpenMRS Framework Usage

Connect for Life™ will be built using the OpenMRS framework that provides a set of useful functionalities in our context.

#### Reuse Existing OpenMRS modules

Accelerate the development by reusing the functionalities that are already implemented in the OpenMRS platform.

#### Contribute to OpenMRS

Contribute as much as possible to the enhancement/extension of the OpenMRS platform by:
* Enhancing existing modules with generic functionalities that are required in Connect for Life™.
* Proposing new modules to be integrated into the platform that have been developed in the Connect for Life™ context.

#### Delivery Channels

Multiple interfaces will allow different actors to interact with the system.
IVR: Connect for Life™ must be able to interact with patient using an IVR system (by calling the patient or by receiving calls)
SMS: Connect for Life™ must be able to notify the clinician using SMS.
WhatsApp: Connect for Life™ must be able to notify the clinician using WhatsApp.
Web interface: A web application will be created for the clinician and the administrator of Connect for Life™. The web Application must work with role based access and show only the menu/pages that the current user is allowed to see given its current role. 
Others: The system must be designed so that another delivery channel can be easily added.

#### Extensibility and Adaptability

It must be intuitive and straightforward for developers to extend the Connect for Life™ platform by adding new modules or modifying existing modules. Appropriate documentation and examples must be provided. The web front end must be easily configurable, changeable and adaptable without the need to modify the business components.

#### Configurability

Connect for Life™ behavior must be easily configurable and customizable out of the box without the need to change code. All configurable behavior must be clearly documented with examples. Intuitive interface need to be available for non-technical people so that they can change the business rules without the intervention of technical staff.

#### Open Source Software

The Connect for Life™ application needs to be built using open source software only. No extra license costs other than infrastructure & IVR must be needed to install and run the system in production mode.

#### Easy Installation and Configuration

Installation must be easy to perform. Little to no manual intervention should be required for the installation. The Connect for Life™ package must include the appropriate documentation that will allow a new user to install, run, and configure the Connect for Life™ application without support.

## Constraints

### Patient privacy

Specific privacy considerations need to be taken into account as the system will hold personal data as well as medical data. Proper encryption mechanism should be used..
When interacting with the IVR system (inbound or outbound calls), the privacy of the patient needs to be protected by an authentication token. This token will be systematically requested prior to every interaction with the IVR system.

### Deployment in Resource Constrained Countries

* Bandwidth: Bandwidth available in the target countries will probably be limited.
* Network coverage: Network coverage might not be optimal in the countries deployed. 
* Devices performances: The devices that will be used in resource constrained countries might have poor performances and display capabilities. Targeted devices must be clearly defined.
* Device compatibility: Some compatibility issue might arise when using older devices mainly browser compatibility for the web application.  

## Connect for Life™ Layered Architecture

From the different architectural goals associated to the Connect for Life™ application, we can clearly understand that Connect for Life™ is more a living platform than static single-purpose software. 
In this context a highly flexible, adaptable and extendable architecture is required and special attention needs to be paid on avoiding negative coupling between consumers and internal business logic. Connect for Life™ will be deployed as a series of modules packaged as OSGI bundles into the OpenMRS OSGi container. This will allow leveraging the power of the hosting OSGi platform.
The presentation logic will be separated from the business logic and packaged in different OSGI bundles to decouple the internal business logic from the channels thru which this logic will be consumed. This will allow modifying and/or extending the different channels without impacting the business components, but also allow modifying the internal business logic without breaking the external facing APIs.
The Connect for Life™ system will be split in 3 different logical layers, each layer must be independent from each other and communication is allowed only through a well defined interface. 

### Connect for Life™ Web Application Layer

HTML/AngularJS (client MVC pattern implementation) web application will consume the REST services exposed by the Web API Layer. The Web application will be completely separated from the other layers.

### Connect for Life™ Web API Layer

Each OpenMRS module has it's own Web API Layer that will encapsulate the core business logic. OSGI services will be exposed so that the services can be consumed by other modules. The services exposed by this layer should be as generic as possible.
Internally, Connect for Life™ modules may use one or multiple OpenMRS modules and will communicate with the framework components using the OpenMRS OSGI services. In any case, the OpenMRS platform will be completely abstracted to the other layers. This separation will allow low coupling between the different layers. Persistence will be archived using the MDS ORM functionality framework which is part of the core platform.

### Connect for Life™ Service Layer

Specific modules will allow handling different channels through which Connect for Life™ functionalities will be consumed. These modules will also be deployed inside the OSGI container and will consume the OSGI services exposed in the Connect for Life™ Web API Layer. A new channel service can easily be plugged into the platform without having any impact on the business components from the Web API Layer. For now, REST Controllers (API for the Web application), ETL module for the MHS integration channel and an IVR and SMS communication channel will be deployed as services and consume the business logic exposed by the Web API layer.

[[/uploads/Architecture.png]]