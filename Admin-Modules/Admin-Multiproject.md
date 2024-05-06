## Table of contents

* [Introduction](#introduction)
* [What is supported by Multiproject](#what-is-supported-by-multiproject)
* [How to configure project](#how-to-configure-project)
* [How to configure project assignments](#how-to-configure-project-assignments)

## Introduction

Multiproject is a module that allows making a lot of configurable things in application depending on a 'Project'. Project is a simple entity stored as a location attribute that can be set when creating/editing a location. 

The main idea of this approach is having multiple implementations on one server and different configuration for each of them.

_Example:_

We want to have Impl_A and Impl_B on one instance. Each of them wants to have different registration form. 

How to solve it?

We create two Projects - Project_ImplA and Project_ImplB -> assign them to locations -> configure appropriate registration forms for them -> assign these forms to appropriate projects. 

From now when the user logs in to the application he will see the registration form that has been assigned to the project connected to the location chosen during logging in.

**This module has no UI so whole configuration is performed via backend.**

## What is supported by Multiproject?

* Apps/Extensions
* Some CfL entities
* Some global properties

Details in [How to configure project assignments](#how-to-configure-project-assignments)

## How to configure project?

Project is a simple database entity (multiproject_project) that has two main required fields:
* **name** - project name, visible in Project select when creating a location, e.g. Test Project
* **slug** - project 'alias', used in backend actions, should not contain any special characters except '-', e.g. test-project

Project entry can be added directly to the database but more convenient method is to call the API that will create appropriate entry in database:

_Endpoint URL_: server_address/openmrs/ws/rest/v1/project

_HTTP Method:_ POST

_Example JSON Body:_

    {
        "name": "Test Project",
        "slug": "test-project"
    }



To verify if project has been added successfully we can list all of the projects using following API:

_Endpoint URL_: server_address/openmrs/ws/rest/v1/project

_HTTP Method:_ GET

## How to configure project assignments?

There are three ways how different things can be assigned to the project:

### 1. New app/extension id with project slug suffix, used for:

 - tiles
 - registration forms
 - widgets on patient dashboard
 - aplication logos

_Examples:_

- main registration form app called 'cflui.registerPatient' is used by default. If you create app called 'cflui.registerPatient**.test-project**' then this app will be visible for users assigned to project with test-project slug.
- main CfL app logo is defined in app extensions called 'cfl.openmrs.logo.ext'. If you create app extension called 'cfl.openmrs.logo.ext**.test-project**' then this app will be visible for users assigned to project with test-project slug.

### 2. New entries in multiproject_project_assignment database table where we configure which object of which class will be assigned to which project, used for:

 - programs
 - patient flags
 - visit statuses
 - visit times
 - visit types
 - messages templates
 
**If any object of a given class has no assignment then it will be available for each project.**
 
Project assignment requires three main fields:

* **project** - uuid of Project to which we want to assign the object
* **objectClass** - fully qualified class name
* **objectId** - object's ID, usually UUID

 
API for creating entry in database:

_Endpoint URL:_ server_address/openmrs/ws/rest/v1/projectAssignment

_HTTP Method:_ POST

_Example JSON Body:_
    
    {
        "project": "59edb919-7e5b-454d-b6d5-91db99060722",
        "objectClass": "org.openmrs.module.visits.api.entity.VisitTime",
        "objectId": "786f87d2-15be-11ee-91ba-0242ac130005"
    }
 
_Result:_ 

**Visit time** with **786f87d2-15be-11ee-91ba-0242ac130005** uuid will be visible for users assigned to Project with **59edb919-7e5b-454d-b6d5-91db9906072**2 uuid.

### 3. New global properties with project slug suffix, used for following GPs:

- [visits.extraSchedulingInformationEnabled](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#visitsextraSchedulingInformationEnabled)
- [visits.outsideDateWindowInformationEnabled](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#visitsoutsideDateWindowInformationEnabled)
- [visits.visitTypesWithTimeWindow](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#visitsvisitTypesWithTimeWindow)
- [visits.upcoming-visits-limit](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#visitsupcoming-visits-limit)
- [visits.past-visits-limit](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#visitspast-visits-limit)
- [visits.visit-form-uris](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#visitsvisit-form-uris)
- [message.daysToCallBeforeVisit.default](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#messagedaysToCallBeforeVisitdefault)
- [visits.shouldCreateFirstVisit](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#visitsshouldCreateFirstVisit)
- [visits.shouldCreateFutureVisit](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#visitsshouldCreateFutureVisit)
- [messages.shouldSendReminderViaSms](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#messagesshouldSendReminderViaSms)
- [messages.shouldSendReminderViaCall](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#messagesshouldSendReminderViaCall)
- [messages.shouldSendReminderViaWhatsApp](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#messagesshouldSendReminderViaWhatsApp)

_Example:_

visits.extraSchedulingInformationEnabled**.test-project** - this GP will be used for users assigned to Project with test-project slug. If does not exist then basic 'visits.extraSchedulingInformationEnabled' GP will be used