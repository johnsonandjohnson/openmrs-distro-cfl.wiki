# Architecture

## Table of contents

* [Introduction](#introduction)
* [Architectural Goals & Constraints](#architectural-goals-constraints)
    * [Goals](#goals)

## Introduction

The Connect for Life™ application is build on top of the OpenMRS open source framework. The framework is build using Java Spring framework. The OpenMRS introduces own solution for modular architecture of the application. The modules are used to tailor the specific OpenMRS implementation to the user's needs. Each modules offers a technical or a functional service that can be leveraged in the context of Connect for Life™.

The OpenMRS is made from the Core which provides common functions of the Medical Record System application and it provides the infrastructore for the modules. Modules can be added or removed during runtime and provide new, or can modify existing functions. Compared to other solutions for modular applications, like OSGi, there are much less requirements to fulfill during the implemnation of a OpenMRS module and more flexibility.

The OpenMRS flexibility allows to have:

* small and simple modules which modify functions from the Core or other modules, leveraging Spring AOP, encapsulating changes specific to the specific implementation;
* modules which provide common utilities for the developers, making the development work less prone to errors and solutions more reliable;
* modules which provide full end-to-end solutions, containing new data models, APIs, pages, integrations with other systems. Although, in the OpenMRS, a single module rarely provides all the functions to fulfill a complex use-case end-to-end, that are usually solved by multiple modules working together.


## Architectural Goals & Constraints

This section describes the main architectural goals and constraints related to the Connect for Life™ application and its implementation. 
It is based on the functional and non-functional requirements available for Connect for Life™ as well as potential constraints imposed by the environment in which the software must operate. 
These goals and constraints will shape our architectural decisions to ensure that the Connect for Life™ solution will meet the needs of the Product Owner and the users. 

### Goals

#### Security

Special attention must be given on securing access to the application and to the infrastructure hosting the application. Role based access rules need to be defined and enforced for each type of actor interacting with the system. This includes IVR, web, phone app, B2B services, and any other channel through which Connect for Life™ services can be consumed.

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

Specific privacy considerations need to be taken into account as the system will hold personal data as well as medical data. Proper encryption mechanism should be used.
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