## Table of contents

* [Introduction](#introduction)
* [What is supported by Multiproject?](#what-is-supported-by-multiproject?)
* [How to configure projects?](#how-to-configure-projects?)
* [How to configure project assignments?](#how-to-configure-project-assignments?)

## Introduction

Multiproject is a module that allows making a lot of configurable things in application depending on a 'Project'. Project is a location attribute that can be set when creating/editing a location. The main idea of this approach is having multiple implementations on one server and different configuration for each of them. 

Example: 
We want to have Impl_A and Impl_B. Each of them wants to have different registration form. How to solve it?
We create two Projects - Project_ImplA and Project_ImplB, assign them to locations, configure appropriate registration forms for them, assign these forms to appropriate projects. From now when the user logs in to the application he will see the registration form that has been assigned to the project connected to the location chosen during logging in.

**This module has no UI so whole configuration is performed via backend.**

## What is supported by Multiproject?

* Tiles on Homepage
* Registration forms
* Programs visible on patient dashboard
* Widgets on patient dashboard
* Patient flags
* Application logo
* Visit statuses
* Visit times
* Visit types
* Message types
* Some of global properties related to Visits:
    * visits.extraSchedulingInformationEnabled
    * visits.holidayWeekdays
    * visits.upcoming-visits-limit
    * visits.past-visits-limit
    * visits.visit-form-uris
    * message.daysToCallBeforeVisit.default
    * visits.shouldCreateFirstVisit
    * visits.shouldCreateFutureVisit
    * messages.shouldSendReminderViaSms
    * messages.shouldSendReminderViaCall
    * messages.shouldsendReminderViaWhatsApp

## How to configure projects?

## How to configure project assignments?