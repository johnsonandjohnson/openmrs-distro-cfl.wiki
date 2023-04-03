# Architecture

## Table of contents

* [Introduction](#introduction)
* [Architectural Goals & Constraints](#architectural-goals---constraints)
    * [Goals](#goals)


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