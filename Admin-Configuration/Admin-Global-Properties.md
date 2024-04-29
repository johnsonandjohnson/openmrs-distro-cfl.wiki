# Global Properties

## Table of contents

* [Introduction](#introduction)
* [Manage global properties](#manage-global-properties)

## Introduction

OpenMRS allows administrators to set global properties (without restarting or recompiling the application), which are configuration variables that the administrator can set via "System Administration". To access, you need to click on "Manage Global Properties”. For accessing it from "Advanced Administration", click the "Advanced Settings” link in the "Maintenance” section. OpenMRS provides a way to add custom configuration in the form of key-value pairs.

More information about Global Properties in OpenMRS can be found [here](https://wiki.openmrs.org/pages/viewpage.action?pageId=17268820).

## Manage global properties

### cfl.adHocMessage.ui.configuration

JSON array configuration of filters available on Adhoc Messages Page. Each filter is a JSON object that consists of following fields:
* label - translation key or static value 
* inputType - type of displayed input
    * STRING - simple text input
    * SELECT_ENTITY_UUID - drop-down with configured options
    * INTEGER - simple number input
    * MULTI_SELECT_STRING - checkboxes with configured options
    * AGE_RANGE - two numbers input to cover the range
* converter - java class name of converter that handles entered input, possible values: PatientFilterAddressFieldStringConverter, PatientFilterAgeToDateConverter, PatientFilterAttributeStringConverter, PatientFilterEntityFieldStringConverter, PatientFilterReceivedDosagesConverter, PatientFilterStringListConverter
* config  - configuration section that may contain three options (all optional):
    * fieldPath - name of backend property (e.g. name of person attribute, patient identifier, person field etc.) convert searches for
    * operator - SQL operator defining how to search values e.g. '=', 'IN' 
    * options - possible values in input fields, can be simple array of string e.g. [ "=", ">", "<", ">=", "<=" ] or JSON array e.g.[ { "label": "CFL Clinic", "value": "8d6c993e-c2cc-11de-8d13-0010c6dffd0f" } ]

_Example:_

`
[
   {
      "label":"cfl.adHocMessage.patientAddress.country",
      "inputType":"STRING",
      "converter":"PatientFilterAddressFieldStringConverter",
      "config":{
         "fieldPath":"country",
         "operator":"="
      }
   },
   {
      "label":"cfl.adHocMessage.patientAttribute.LocationAttribute",
      "inputType":"SELECT_ENTITY_UUID",
      "converter":"PatientFilterAttributeStringConverter",
      "config":{
         "fieldPath":"LocationAttribute",
         "operator":"=",
         "options":[
            {
               "label":"CFL Clinic",
               "value":"8d6c993e-c2cc-11de-8d13-0010c6dffd0f"
            }
         ]
      }
   },
   {
      "label":"cfl.adHocMessage.patientAttribute.Vaccination_program",
      "inputType":"STRING",
      "converter":"PatientFilterAttributeStringConverter",
      "config":{
         "fieldPath":"Vaccination program",
         "operator":"="
      }
   },
   {
      "label":"cfl.adHocMessage.custom.ReceivedDosages",
      "inputType":"INTEGER",
      "converter":"PatientFilterReceivedDosagesConverter",
      "config":{
         "options":[
            "=",
            ">",
            "<",
            ">=",
            "<="
         ]
      }
   },
   {
      "label":"cfl.adHocMessage.patient.gender",
      "inputType":"MULTI_SELECT_STRING",
      "converter":"PatientFilterStringListConverter",
      "config":{
         "fieldPath":"gender",
         "options":[
            "M",
            "F",
            "O"
         ]
      }
   },
   {
      "label":"cfl.adHocMessage.patient.age",
      "inputType":"AGE_RANGE",
      "converter":"PatientFilterAgeToDateConverter",
      "config":{
         "fieldPath":"birthdate"
      }
   }
]
`
### cfl.captchaEnable

This property is responsible for determining whether captcha should appear on the login page or not.
**Note:** Enabling captcha without adding the global properties for the secret key and the site key will block everyone, including the admin, from logging in. Make sure this doesn't happen.

_Example:_

false

### cfl.creationPatientTemplatesAfterRegistration

Determines whether patient templates should be created after patient registration automatically. If yes, channel type needs to be provided. If not, leave the empty value

_Example:_

SMS

### cfl.distro.bootstrapped

Indicates that CFL distribution has been installed and all 'run only once' updates has been executed.

_Example:_

false

### cfl.environment

This property is responsible for determining whether the CFL logo and message "Welcome to Connect for Life" should be shown on the login page or not. When value is set to 'Staging' (irrespective of case) the logo and welcome-message are hidden.

_Example:_

Staging

### cfl.findPerson.filter.strategy

Used to specify Spring bean name which points on strategy dedicated for filtering people displayed in the people overview (eg. to display only caregivers). If empty, results will not be filtered.

_Example:_

cfl.findPersonWithoutRelationshipOrWithCaregiverRoleStrategy

### cfl.lastViewedPatientSizeLimit

Specifies the system wide number of people to store as last viewed for a single user, defaults to 50 if not specified

_Example:_

30

### cfl.notificationTemplate.adhoc.sms

The Velocity template for Ad Hoc SMS message. The optional placeholder ##message## is replaced by a JSON-escaped message text provided by Ad Hoc UI user. The template is evaluated with the usual message notification context.

_Example:_

`{ "message": "##message##" }`

### cfl.notificationTemplate.adhoc.whatsapp

The Velocity template for Ad Hoc WhatsApp message. The optional placeholder ##message## is replaced by a JSON-escaped message text provided by Ad Hoc UI user. The template is evaluated with the usual message notification context.

_Example:_

`{ "message": "##message##" }`

### cfl.patientFlagsOverviewIdentifierForSearch

Patient identifier type by which searching for patients on flags overview page is performed

_Example: _

OpenMRS ID

### cfl.patientRegistrationCallFlowName

Initially it was intended to be used for the name of callflow played during the welcome message, but this value must be the name of main flow (usually it is MainFlow)

_Example:_

MainFlow

### cfl.person.attribute.identifier

Used to specify the UUID of person attribute type which will be used to store the additional person identifier value.

_Example:_

ffb6b2bc-ac7b-4807-8afd-f9464cb14003

### cfl.person.attribute.location

Specifies attribute type used to store information about person location.

_Example:_

LocationAttribute

### cfl.person.attributeType.emailAddressUuid

The UUID of person attribute type for an email address

_Example:_

58cb9e76-75a1-4f49-956f-4ff6d0e02312

### cfl.person.attributeType.telephoneNumberUuid

The UUID of person attribute type for a telephone number

_Example:_

14d4f066-15f5-102d-96e4-000c29c2a5d7

### cfl.person.identifier.source

Used to specify the ID or UUID of idgen identifier source which will be used to generate person identifier.

_Example:_

1

### cfl.personHeader.identifier.label

Stores the label (or translation key) for person id displayed on person header.

_Example:_

cfl.personHeader.identifier.label

### cfl.possibleRelationshipTypes

Comma separated list of relationship types UUIDs which can be use with the CFL person relationship fragment. If null then all possible types will be used.

_Example:_

acec590b-825e-45d2-876a-0028f174903d

### cfl.redirectToPersonDashboard

true/false flag that decides if CFL module can override the patient's coreapps dashboard by redirecting to CFLm person dashboard. Default value: false (true in CfL-only distribution)

_Example:_

true

### cfl.rolesExcludedFromUI

Comma separated list of user role UUIDS that should be hidden in UI selects with roles

_Example:_

774b2af3-6437-4e5a-a310-547554c7c65c,f7fd42ef-880e-40c5-972d-e4ae7c990de2,ab2160f6-0941-430c-9752-6714353fbd3c,f089471c-e00b-468e-96e8-46aea1b339af,8d94f280-c2cc-11de-8d13-0010c6dffd0f,922c166d-0a39-47bc-a6a3-d402134e1291

### cfl.scheduledTasksToDelete.classNames

Property created to store names of classes for scheduled tasks, which are no longer needed and just clutter the database. All tasks containing class names from this property will be removed by Scheduled Tasks Cleanup JobUse "," sign to separate class names

_Example:_

org.openmrs.module.messages.api.scheduler.job.ServiceGroupDeliveryJobDefinition

### cfl.shouldDisableAppsAndExtensions

Used to determine if the module should disable specified apps and extensions on module startup. Possible values: true/false. Note: the server need to be restart after change this GP and in order to revert those changes you need to manually clean the appframework_component_state table

_Example:_

true

### cfl.showAgePersonHeader

Determines whether to show age in person header.

_Example:_

true

### cfl.showGenderPersonHeader

Determines whether to show gender in person header.

_Example:_

false

### cfl.showStackTraceInErrorPage

Determines whether the error pages should show exception stack traces. For security reasons, stack traces on error pages should be hidden in productive environments. Default: false

_Example:_

true

### cfl.supportedActorType

The supported actor type which will be used to determine if the redirection to separate dashboard should be shown.

_Example:_

acec590b-825e-45d2-876a-0028f174903d

### cfl.supportedActorType.actorPosition

_Example:_

A

### cfl.vaccination.listener

The name of listener which has to be responsible for the scheduling of visits according to the program defined in parameter cfl.vaccines. Use VaccinationEncounterListener to have visits scheduled after an Encounter for occurred visit is created, the date-time of the encounter is used to calculate time (usually this is actual date of the visit) of the future visits, see cfl.vaccination.visit.encounterType.uuid.list. Use UpdatingVisitListener to have visits scheduled when there are no encounters created, the visit start date is going to be used to calculate the times of the following visits.

_Example:_

UpdatingVisitListener

### cfl.vaccination.visit.encounterType.uuid.list

Comma separated list of Encounter Type UUIDs of the Encounters created when Vaccination visit occurs. This creation of these Encounter triggers the next vaccination visit scheduling.

_Example:_

968789ca-e9c4-492f-b1dc-101fd1aa2026

### cfl.vaccinationInformationEnabled

Specifies if vaccination information available. Required to be set 'true' for scheduling future visits.

_Example:_

true

### cfl.vaccines

Stores JSON configuration about vaccination programs

_Example:_

`[
   {
      "name":"Dengue",
      "numberOfDose":12,
      "visits":[
         {
            "doseNumber":1,
            "nameOfDose":"Enrollment",
            "visitTime":"Clinic",
            "numberOfFutureVisit":1,
            "lowWindow":3,
            "midPointWindow":0,
            "upWindow":3
         },
         {
            "doseNumber":2,
            "nameOfDose":"Day 2 Visit",
            "visitTime":"Clinic",
            "numberOfFutureVisit":1,
            "lowWindow":3,
            "midPointWindow":1,
            "upWindow":3
         },
         {
            "doseNumber":3,
            "nameOfDose":"Day 3 Visit",
            "visitTime":"Clinic",
            "numberOfFutureVisit":1,
            "lowWindow":3,
            "midPointWindow":2,
            "upWindow":3
         },
         {
            "doseNumber":4,
            "nameOfDose":"Day 5 Visit",
            "visitTime":"Clinic",
            "numberOfFutureVisit":1,
            "lowWindow":3,
            "midPointWindow":4,
            "upWindow":3
         },
         {
            "doseNumber":5,
            "nameOfDose":"Day 9 Visit",
            "visitTime":"Clinic",
            "numberOfFutureVisit":1,
            "lowWindow":3,
            "midPointWindow":8,
            "upWindow":3
         },
         {
            "doseNumber":6,
            "nameOfDose":"Day 13 Visit",
            "visitTime":"Clinic",
            "numberOfFutureVisit":1,
            "lowWindow":3,
            "midPointWindow":12,
            "upWindow":3
         },
         {
            "doseNumber":7,
            "nameOfDose":"Day 17 Visit",
            "visitTime":"Clinic",
            "numberOfFutureVisit":1,
            "lowWindow":3,
            "midPointWindow":16,
            "upWindow":3
         },
         {
            "doseNumber":8,
            "nameOfDose":"Day 21 Visit",
            "visitTime":"Clinic",
            "numberOfFutureVisit":1,
            "lowWindow":3,
            "midPointWindow":20,
            "upWindow":3
         },
         {
            "doseNumber":9,
            "nameOfDose":"Day 25 Visit",
            "visitTime":"Clinic",
            "numberOfFutureVisit":1,
            "lowWindow":3,
            "midPointWindow":24,
            "upWindow":3
         },
         {
            "doseNumber":10,
            "nameOfDose":"Day 28 Visit",
            "visitTime":"Clinic",
            "numberOfFutureVisit":1,
            "lowWindow":3,
            "midPointWindow":27,
            "upWindow":3
         },
         {
            "doseNumber":11,
            "nameOfDose":"Day 40 Visit",
            "visitTime":"Clinic",
            "numberOfFutureVisit":1,
            "lowWindow":3,
            "midPointWindow":39,
            "upWindow":3
         },
         {
            "doseNumber":12,
            "nameOfDose":"Day 50 Visit",
            "visitTime":"Clinic",
            "numberOfFutureVisit":0,
            "lowWindow":3,
            "midPointWindow":49,
            "upWindow":3
         }
      ]
   }
]`


### cflui.reportsDataVisualizationConfiguration

Stores JSON configuration when saving Charts configuration page.

_Example:_

-- It shouldn't be set manually --

### google.recaptcha.secret.key

This property is responsible for storing the captcha secret key. Without this secret key, captcha will not work.
To obtain the secret key register the website on the Google Recaptcha website [https://www.google.com/recaptcha/admin](https://www.google.com/recaptcha/admin).

### google.recaptcha.site.key

This property is responsible for storing the captcha site key. Without this site key, captcha will not work.
To obtain the site key register the website on the Google Recaptcha website [https://www.google.com/recaptcha/admin](https://www.google.com/recaptcha/admin).

### google.recaptcha.max.failed.attempts

This property is responsible for determining the maximum allowed number of failed attempts in captcha. Once reached the maximum attempts the user's IP will get blocked for 4 hours.

_Example:_

5

### locale.allowed.list

Comma delimited list of locales allowed for use in the system.

_Example:_

en, en_GB, es, fr, it, pt

### log.level

Logging levels for log4j.xml. Valid format is class:level,class:level. If class not specified, 'org.openmrs.api' presumed. Valid levels are trace, debug, info, warn, error or fatal

_Example:_

org.openmrs.api:info,org.openmrs.module.callflows:debug,org.openmrs.module.messages:info

### message.consent.validation

Determines whether patient should get ACTIVATED status by default after patient registration. If 'true' patient will get NO_CONSENT status, if 'false' - ACTIVATED. 

_Example:_ 

true

### message.daysToCallBeforeVisit.default

Used to determine the how many days before visit reminder should be scheduled. If the property stores negative values then the visit reminder will be sent after visit.

_Example:_

1,7

### message.personStatus.configuration

JSON configuration for styles of each possible person status value in old CfL header. This global property is used in source code but the value is not important because it is not taken into account in the new header.

### message.personStatus.reason.values

Comma separated list of possible values for changing the person status to DEACTIVATED. 

_Example:_

Deceased,Lost to Follow Up,Temporary pause,On vacation,Transferred,Other

### messages.actor.types

Comma separated list of relationship types used to control the list of possible targets of message (not including the patient as a target).

_Example:_

<relationshipTypeUuid>:<directionOfRelationship>,<secondRelationshipTypeUuid>:<directionOfRelationship>

### messages.benchmarkPeriod

Used to specify the number of days from which adherence trend is calculated

_Example:_

7

### messages.callConfig

The string value representing the default value of call configuration used to make calls. It is used when call task itself does not contain call config from some reason.

_Example:_

nexmo



TBC..