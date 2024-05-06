# Global Properties

## Table of contents

* [Introduction](#introduction)

  |Global property name| Global property name|
  |:---  | :--- |
  |[cfl.adHocMessage.ui.configuration](#cfladHocMessageuiconfiguration)|[cfl.captchaEnable](#cflcaptchaEnable)
  |[cfl.creationPatientTemplatesAfterRegistration](#cflcreationPatientTemplatesAfterRegistration)|[cfl.distro.bootstrapped](#cfldistrobootstrapped)|
  |[cfl.environment](#cflenvironment)|[cfl.findPerson.filter.strategy](#cflfindPersonfilterstrategy)|
  |[cfl.lastViewedPatientSizeLimit](#cfllastViewedPatientSizeLimit)|[cfl.notificationTemplate.adhoc.sms](#cflnotificationTemplateadhocsms)|
  |[cfl.notificationTemplate.adhoc.whatsapp](#cflnotificationTemplateadhocwhatsapp)|[cfl.patientFlagsOverviewIdentifierForSearch](#cflpatientFlagsOverviewIdentifierForSearch)|
  |[cfl.patientRegistrationCallFlowName](#cflpatientRegistrationCallFlowName)|[cfl.person.attribute.identifier](#cflpersonattributeidentifier)|
  |[cfl.person.attribute.location](#cflpersonattributelocation)|[cfl.person.attributeType.emailAddressUuid](#cflpersonattributeTypeemailAddressUuid)|
  |[cfl.person.attributeType.telephoneNumberUuid](#cflpersonattributeTypetelephoneNumberUuid)|[cfl.person.identifier.source](#cflpersonidentifiersource)|
  |[cfl.personHeader.identifier.label](#cflpersonHeaderidentifierlabel)|[cfl.possibleRelationshipTypes](#cflpossibleRelationshipTypes)|
  |[cfl.redirectToPersonDashboard](#cflredirectToPersonDashboard)|[cfl.rolesExcludedFromUI](#cflrolesExcludedFromUI)|
  |[cfl.scheduledTasksToDelete.classNames](#cflscheduledTasksToDeleteclassNames)|[cfl.shouldDisableAppsAndExtensions](#cflshouldDisableAppsAndExtensions)|
  |[cfl.showAgePersonHeader](#cflshowAgePersonHeader)|[cfl.showGenderPersonHeader](#cflshowGenderPersonHeader)|
  |[cfl.showStackTraceInErrorPage](#cflshowStackTraceInErrorPage)|[cfl.supportedActorType](#cflsupportedActorType)|
  |[cfl.supportedActorType.actorPosition](#cflsupportedActorTypeactorPosition)|[cfl.vaccination.listener](#cflvaccinationlistener)|
  |[cfl.vaccination.visit.encounterType.uuid.list](#cflvaccinationvisitencounterTypeuuidlist)|[cfl.vaccinationInformationEnabled](#cflvaccinationInformationEnabled)|
  |[cfl.vaccines](#cflvaccines)|[cflui.reportsDataVisualizationConfiguration](#cfluireportsDataVisualizationConfiguration)|
  |[google.recaptcha.secret.key](#googlerecaptchasecretkey)|[google.recaptcha.site.key](#googlerecaptchasitekey)|
  |[google.recaptcha.max.failed.attempts](#googlerecaptchamaxfailedattempts)|[locale.allowed.list](#localeallowedlist)|
  |[log.level](#loglevel)|[message.consent.validation](#messageconsentvalidation)|
  |[message.daysToCallBeforeVisit.default](#messagedaysToCallBeforeVisitdefault)|[message.personStatus.configuration](#messagepersonStatusconfiguration)|
  |[message.personStatus.reason.values](#messagepersonStatusreasonvalues)|[messages.actor.types](#messagesactortypes)|
  |[messages.benchmarkPeriod](#messagesbenchmarkPeriod)|[messages.callConfig](#messagescallConfig)|
  |[messages.concept.attributeType.answerRegex.uuid](#messagesconceptattributeTypeanswerRegexuuid)|[messages.concept.attributeType.imageUrl.uuid](#messagesconceptattributeTypeimageUrluuid)|
  |[messages.concept.attributeType.messageText.uuid](#messagesconceptattributeTypemessageTextuuid)|[messages.concept.attributeType.providerTemplateName.uuid](#messagesconceptattributeTypeproviderTemplateNameuuid)
  |[messages.concept.defaultITRMessage.uuid](#messagesconceptdefaultITRMessageuuid)|[messages.cutOffScoreForAdherenceTrend](#messagescutOffScoreForAdherenceTrend)|
  |[messages.cutOffScoreForHighMediumAdherenceLevel](#messagescutOffScoreForHighMediumAdherenceLevel)|[messages.cutOffScoreForMediumLowAdherenceLevel](#messagescutOffScoreForMediumLowAdherenceLevel)|
  |[messages.dailyAdherenceQuestion.uuid](#messagesdailyAdherenceQuestionuuid)|[messages.defaultFlow](#messagesdefaultFlow)|
  |[messages.defaultUserTimezone](#messagesdefaultUserTimezone)|[messages.maxNumberOfAttempts](#messagesmaxNumberOfAttempts)|
  |[messages.messageDeliveryJobInterval](#messagesmessageDeliveryJobInterval)|[messages.messageDeliveryJobStartTime](#messagesmessageDeliveryJobStartTime)|
  |[messages.notificationTemplate.adherence-feedback](#messagesnotificationTemplateadherence-feedback)|[messages.notificationTemplate.adherence-report-daily](#messagesnotificationTemplateadherence-report-daily)|
  |[messages.notificationTemplate.adherence-report-weekly](#messagesnotificationTemplateadherence-report-weekly)|[messages.notificationTemplate.health-tip](#messagesnotificationTemplatehealth-tip)|
  |[messages.notificationTemplate.injectedServices](#messagesnotificationTemplateinjectedServices)|[messages.notificationTemplate.visit-reminder](#messagesnotificationTemplatevisit-reminder)|
  |[messages.notificationTemplate.welcome-message](#messagesnotificationTemplatewelcome-message)|[messages.reschedulingStrategy](#messagesreschedulingStrategy)|
  |[messages.serviceResultsHandlers](#messagesserviceResultsHandlers)|[messages.shouldSendReminderViaCall](#messagesshouldSendReminderViaCall)|
  |[messages.shouldSendReminderViaSms](#messagesshouldSendReminderViaSms)|[messages.shouldSendReminderViaWhatsApp](#messagesshouldSendReminderViaWhatsApp)|
  |[messages.smsConfig](#messagessmsConfig)|[messages.statusesEndingCallflow](#messagesstatusesEndingCallflow)|
  |[messages.timeIntervalToNextReschedule](#messagestimeIntervalToNextReschedule)|[messages.weeklyAdherenceQuestion.uuid](#messagesweeklyAdherenceQuestionuuid)|
  |[messages.whatsAppConfig](#messageswhatsAppConfig)|[metadatadeploy.bundle.version.org.openmrs.module.*](#metadatadeploybundleversionorgopenmrsmodule)|
  |[sms.defaultUserTimezone](#smsdefaultUserTimezone)|[sms.incoming.message.handlers.disabled](#smsincomingmessagehandlersdisabled)|
  |[sms.scheduledMessagesDetails](#smsscheduledMessagesDetails)|[sms.velocity-template.context.beans.map](#smsvelocity-templatecontextbeansmap)|
  |[visits.encounterDatetimeValidation](#visitsencounterDatetimeValidation)|[visits.extraSchedulingInformationEnabled](#visitsextraSchedulingInformationEnabled)|
  |[visits.isMissedVisitChangerShouldBeCreated](#visitsisMissedVisitChangerShouldBeCreated)|[visits.minimumVisitDelayToAutomaticallyMarkItAsMissed](#visitsminimumVisitDelayToAutomaticallyMarkItAsMissed)|
  |[visits.outsideDateWindowInformationEnabled](#visitsoutsideDateWindowInformationEnabled)|[visits.past-visits-limit](#visitspast-visits-limit)|
  |[visits.shouldCreateFirstVisit](#visitsshouldCreateFirstVisit)|[visits.shouldCreateFutureVisit](#visitsshouldCreateFutureVisit)|
  |[visits.upcoming-visits-limit](#visitsupcoming-visits-limit)|[visits.visit-form-uris](#visitsvisit-form-uris)|
  |[visits.visit-times](#visitsvisit-times)|[visits.visitTypesWithTimeWindow](#visitsvisitTypesWithTimeWindow)|

## Introduction

OpenMRS allows administrators to set global properties (without restarting or recompiling the application), which are configuration variables that the administrator can set via "System Administration". To access, you need to click on "Manage Global Properties”. For accessing it from "Advanced Administration", click the "Advanced Settings” link in the "Maintenance” section. OpenMRS provides a way to add custom configuration in the form of key-value pairs.

More information about Global Properties in OpenMRS can be found [here](https://wiki.openmrs.org/pages/viewpage.action?pageId=17268820).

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

```yaml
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
```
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

_Example:_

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
```yaml
[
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
]
```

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

relationshipTypeUuid:directionOfRelationship,secondRelationshipTypeUuid:directionOfRelationship

### messages.benchmarkPeriod

Used to specify the number of days from which adherence trend is calculated

_Example:_

7

### messages.callConfig

The string value representing the default value of call configuration used to make calls. It is used when call task itself does not contain config from some reason.

_Example:_

nexmo

### messages.concept.attributeType.answerRegex.uuid

The UUID of Concept Attribute Type with Answer Regex. The Answer Regex Concept attribute stores Regex used to determine if the message represented by given Concept is an answer to the sent message. Used in Interactive Text Response feature.

_Example:_

f91156bb-07c8-4c1c-8e3a-3a1f9534d416

### messages.concept.attributeType.imageUrl.uuid

The UUID of Concept Attribute Type with image URL to send as message. Used in Interactive Text Response feature.

_Example:_

f8843b18-6f1b-4d2d-b9fe-fcd02c70f16d

### messages.concept.attributeType.messageText.uuid

The UUID of Concept Attribute Type with message text. Used in Interactive Text Response feature.

_Example:_

b87966bf-9093-47dd-9e02-d00ffba7a60f

### messages.concept.attributeType.providerTemplateName.uuid

The UUID of Concept Attribute Type with message provider name of with template of the message defined by Concept. The template name is optional and informs system that instead sending the message text directly it should send the template name and resolved parameters, the provider will build the final message text. Used in Interactive Text Response feature.

_Example:_

02ee6afb-3ede-4d8d-8534-6236a8d275fd

### messages.concept.defaultITRMessage.uuid

The UUID of Concept with default ITR message. The default message is sent whenever no other Concept's Answer Regex fits the sent message. Used in Interactive Text Response feature.

_Example:_

be771b6b-06e1-11ef-86a0-0242ac120002

### messages.cutOffScoreForAdherenceTrend

Used to specify a percentage cut-off score for adherence trend.

_Example:_

5

### messages.cutOffScoreForHighMediumAdherenceLevel

Used to specify a percentage cut-off score for High-Medium adherence level

_Example:_

90

### messages.cutOffScoreForMediumLowAdherenceLevel

Used to specify a percentage cut-off score for Medium-Low adherence level

_Example:_

70

### messages.dailyAdherenceQuestion.uuid

The UUID of Concept which represents a question of actor responses with daily adherence data. The Actor Responses with this Concept are taken into account during calculation of Adherence Feedback for an Adherence report daily.

_Example:_

e387f386-15fd-4ddd-8460-effa47cd4a11

### messages.defaultFlow

The string value representing the default value of call flow used to make calls. Usually it will be MainFlow.

_Example:_

MainFlow

### messages.defaultUserTimezone

The timezone which represents end user timezone. The message module events and best contact time are interpreted with this timezone.

_Example:_

Europe/Brussels

### messages.maxNumberOfAttempts

Used to determine the number of maximum attempts that can be taken for failing ScheduledServices. After exceeding the number of retries, services will be denied rescheduling next task. Changing this value will not influence on tasks which already exceeded the counter. In the primary approach, it is designed to be used by the strategy FailedMessageReschedulingStrategy.

_Example:_

3

### messages.messageDeliveryJobInterval

The integer value represents the interval (in seconds) of launching the job which will schedule tasks for the upcoming messages. A server reboot is required to effect changes.

_Example:_

86400

### messages.messageDeliveryJobStartTime

Time in format HH:mm (24-hour format, system timezone) that determines start time of Message Delivery job. If there is no value configured then default value will be used: 00:15. To apply the changes server restart is required.

_Example:_

00:15

### messages.notificationTemplate.adherence-feedback

The notification template (used for text messages like SMS/WhatsApp) for adherence feedback message type.

_Example:_

`
#set ($uuidClazz = $openmrsContext.loadClass('java.util.UUID'))
#set ($openmrs_id = $uuidClazz.randomUUID().toString())
#set($logFactory = $openmrsContext.loadClass("org.apache.commons.logging.LogFactory"))
#set($log = $logFactory.getLog("org.openmrs.scheduler.tasks.TaskThreadedInitializationWrapper"))

#set($af = $adherenceFeedbackService.getAdherenceFeedback($patient.getId(), $actor.getId()))
#set($daf = $af.get("Adherence report daily"))
#set($waf = $af.get("Adherence report weekly"))

#set($adhLevel = '')
#set($adhTrend = '')
#if($daf.getNumberOfDays() > 0)
  ##daily adherence
  #set($adhLevel = $daf.getAdherenceLevel())
  #set($adhTrend = $daf.getAdherenceTrend())
#else
  ##weekly adherence
  #set($adhLevel = $waf.getAdherenceLevel())
  #set($adhTrend = $waf.getAdherenceTrend())
#end

#set($textToRead = "")
#if($patient.getId().equals($actor.getId()))
  #set($textToRead = "Your adherence for past week is $adhLevel and compare to last week your adherence trend is $adhTrend")
#else
  #set($textToRead = "Your patient's adherence for past week is $adhLevel and compare to last week your patient's adherence trend is $adhTrend")
#end
{ message:"$textToRead", openmrs_id:"$openmrs_id" }
`

### messages.notificationTemplate.adherence-report-daily

The notification template (used for text messages like SMS/WhatsApp) for adherence report daily message type.

_Example:_

```yaml
#set ($uuidClazz = $openmrsContext.loadClass('java.util.UUID'))
#set ($openmrs_id = $uuidClazz.randomUUID().toString())
#set ($patientName = $patient.getPersonName().toString().replaceAll("[^A-Za-z0-9 ']"," "))
#set ($caregiverName = $actor.getPersonName().toString().replaceAll("[^A-Za-z0-9 ']"," "))
#set($textToRead = "")
#if($patient.getId().equals($actor.getId()))
 #set($textToRead = "Hello $patientName, Your dosage is scheduled to be taken now. Please take your dosage.")
#else
 #set($textToRead = "Hello $caregiverName, Your patient's dosage is scheduled to be taken now.")
#end
{ message:"$textToRead", openmrs_id:"$openmrs_id" }
```

### messages.notificationTemplate.adherence-report-weekly

The notification template (used for text messages like SMS/WhatsApp) for adherence report weekly message type.

_Example:_

```yaml
#set ($uuidClazz = $openmrsContext.loadClass('java.util.UUID'))
#set ($openmrs_id = $uuidClazz.randomUUID().toString())
#set ($patientName = $patient.getPersonName().toString().replaceAll("[^A-Za-z0-9 ']"," "))
#set ($caregiverName = $actor.getPersonName().toString().replaceAll("[^A-Za-z0-9 ']"," "))
#set($textToRead = "")
#if($patient.getId().equals($actor.getId()))
 #set($textToRead = "Hello $patientName, Your dosage is scheduled to be taken. Please take your dosage as prescribed.")
#else
 #set($textToRead = "Hello $caregiverName, Your patient's dosage is scheduled to be taken.")
#end
{ message:"$textToRead", openmrs_id:"$openmrs_id" }
```

### messages.notificationTemplate.health-tip

The notification template (used for text messages like SMS/WhatsApp) for health tip message type.

_Example:_

```yaml
#set ($uuidClazz = $openmrsContext.loadClass('java.util.UUID'))
#set ($openmrs_id = $uuidClazz.randomUUID().toString())
#set ($healthTip = $healthTipService.getNextHealthTipToPlay($patient.getId(), $actor.getId(), ""))
#set ($localeClass = $conceptDAO.getClass().forName("java.util.Locale"))
#set ($healthTipText = $healthTip.getDescription().getDescription())
{ message:"$healthTipText", openmrs_id:"$openmrs_id"}
#set ($dummy = $messagesService.registerResponse($actor.getId(), $patient.getId(), $message_group_id, 'SCHEDULED_SERVICE_GROUP', $healthTip.getId(), '', 55191, '', $DateUtil.now()))
```

### messages.notificationTemplate.injectedServices

Comma-separated values which represent the map of services which should be injected into the messaging notification template.

_Example:_
```yanl
patientService:patientService,cflPersonService:cflPersonService,messagesService:messages.messagingService,personService:personService,personDAO:personDAO,conceptDAO:conceptDAO,locationService:locationService,messagingGroupService:messages.messagingGroupService,openmrsContext:context,patientTemplateService:messages.patientTemplateService,healthTipService:messages.healthTipService,adherenceFeedbackService:messages.adherenceFeedbackService
```

### messages.notificationTemplate.visit-reminder

The notification template (used for text messages like SMS/WhatsApp) for visit reminder message type.

_Example:_

```yaml
#set ($uuidClazz = $openmrsContext.loadClass('java.util.UUID'))
#set ($openmrs_id = $uuidClazz.randomUUID().toString())
#set ($integerClazz = $openmrsContext.loadClass('java.lang.Integer'))
#set ($stringClazz = $openmrsContext.loadClass('java.lang.String'))
#set ($simpleDateFormat = $openmrsContext.loadClass('java.text.SimpleDateFormat').getDeclaredConstructor($stringClazz).newInstance('yyyy-MM-dd'))
#set ($visitTypeIdInteger = $integerClazz.parseInt($visitTypeId))
#set ($visitPurpose = $openmrsContext.getVisitService().getVisitType($visitTypeIdInteger).getName())
#set ($patientName = $patient.getGivenName().toString().replaceAll("[^A-Za-z0-9 ']"," "))
#set ($caregiverName = $actor.getPersonName().toString().replaceAll("[^A-Za-z0-9 ']"," "))

#set($dengueClinicUuid="a1cd1595-cfdf-43d9-a796-f44c3ac1097e")
#set($patientLocationUuid=$patient.getAttribute("LocationAttribute").getValue())

#if($dengueClinicUuid.equals($patientLocationUuid))
  #set ($originalDateFormat = $openmrsContext.loadClass('java.text.SimpleDateFormat').getDeclaredConstructor($stringClazz).newInstance('yyyy-MM-dd'))
  #set ($targetDateFormat = $openmrsContext.loadClass('java.text.SimpleDateFormat').getDeclaredConstructor($stringClazz).newInstance('dd/MM/yyyy'))
  #set ($visitDateTime=$targetDateFormat.format($originalDateFormat.parse($dateStarted)))
{ message: "af4d2772_03fb_4b19_8310_8aebc3aee1b1:missed_visit_reminder_v1", parameterValuesArray:"[{\"default\":\"$patientName\"},{\"default\":\"$visitDateTime\"}]", locale:"pt_BR",config:"DengueNexmo" }
#else
  #set($textToRead1 = "")
  #if($patient.getId().equals($actor.getId()))
    #set($textToRead1 = "Hello $patientName, You have a")
  #else
    #set($textToRead1 = "Hello $caregiverName, Your patient has a")
  #end
  #if($timeStarted)
    #set($visitTime = " at $timeStarted")
  #else
    #set($visitTime = "")
  #end
  #set($textToRead2 = "visit scheduled for $simpleDateFormat.format($simpleDateFormat.parse($dateStarted))$visitTime for the purpose of $visitPurpose.")
{ message:"$textToRead1 $textToRead2", openmrs_id:"$openmrs_id" }
#end
```

### messages.notificationTemplate.welcome-message

The notification template (used for text messages like SMS/WhatsApp) for welcome message type.

```yaml
#set($dengueClinicUuid="a1cd1595-cfdf-43d9-a796-f44c3ac1097e")
#set($patientName=$patient.getGivenName())
#set($patientLocationUuid=$patient.getAttribute("LocationAttribute").getValue())
#if($dengueClinicUuid.equals($patientLocationUuid))
{ message: "af4d2772_03fb_4b19_8310_8aebc3aee1b1:hello_message_v3", parameterValuesArray:"[{\"default\":\"$patientName\"}]", locale:"pt_BR",config:"DengueNexmo"}
#else
{ message: "Hello in CFL Development server, default SMS provider",config:"DefaultNexmo"}
#end
```

### messages.reschedulingStrategy

Used to determine the name of the Spring Bean which should be used to handle the reschedule logic. The value could represent multiple strategies. Each of them is dedicated to a specific channel type. The particular bean is represented by channel name and bean name separated by a colon. If the system supports multiple channels next entries must be separated by a comma. Example of usage: 'channelType1:beanName1,channelType2:beanName2'.

_Example:_

SMS:messages.failedAndPendingMessagesReschedulingStrategy,Call:messages.failedAndPendingMessagesReschedulingStrategy

### messages.serviceResultsHandlers

Used to determine the name of the Spring Bean which should be used to handle the service results. The value could represent multiple handlers. Each of them is dedicated to a specific channel type. The particular bean is represented by channel name and bean name separated by a colon. If the system supports multiple channels next entries must be separated by a comma. Example of usage: 'channelType1:beanName1,channelType2:beanName2'.

_Example:_

SMS:messages.smsServiceResultHandlerService,Call:messages.callFlowServiceResultHandlerService,WhatsApp:messages.whatsAppServiceResultHandlerService

### messages.shouldSendReminderViaCall

Determines whether visit reminder with Call channel should be configured automatically after patient registration

_Example:_

false

### messages.shouldSendReminderViaSms

Determines whether visit reminder with SMS channel should be configured automatically after patient registration

_Example:_

true

### messages.shouldSendReminderViaWhatsApp

Determines whether visit reminder with WhatsApp channel should be configured automatically after patient registration

_Example:_

true

### messages.smsConfig

The string value representing the default value of sms configuration used to send sms. It is used when SMS task itself does not contain config from some reason.

_Example:_

nexmoSMS

### messages.statusesEndingCallflow

Comma-separated values which points statuses describing call which have ended flow in the Callflow module.

_Example:_

ANSWERED,UNANSWERED,MACHINE,BUSY,CANCELLED,FAILED,REJECTED,NO_ANSWER,TIMEOUT,COMPLETED,UNKNOWN

### messages.timeIntervalToNextReschedule

Used to determine the time (in seconds) when the task for retry will be scheduled. The retry time will be set according to the time when the system gets registerAttempt response from the service plus the number of second expressed in the value of this property.

_Example:_

900

### messages.weeklyAdherenceQuestion.uuid

The UUID of Concept which represents a question of actor responses with weekly adherence data. The Actor Responses with this Concept are taken into account during calculation of Adherence Feedback for an Adherence report weekly.

_Example:_

e1b9b42d-5901-4f34-b1c7-af53e238cba2

### messages.whatsAppConfig

The string value representing the default value of WhatsApp configuration used to send WhatsApp messages. It is used when WhatsApp task itself does not contain config from some reason.

_Example:_

nexmoWhatsApp

### metadatadeploy.bundle.version.org.openmrs.module.*

Global properties with this prefix define which version of default code is currently uploaded on server. Values are generated automatically - shouldn't be changed manually.

### sms.defaultUserTimezone

The timezone which represents end user timezone. The SMS module use this value to interpreted time on UI.

_Example:_

Etc/GMT

### sms.incoming.message.handlers.disabled

Specifies if all incoming message handlers have to be disabled. Disabling all handlers, means any SMS/WhatsApp communication coming to the system is going to be ignored (the audit is still performed, the incoming messages are saved in DB!).

_Example:_

false

### sms.scheduledMessagesDetails

JSON configuration for scheduling SMSon predefined interval. Each object consist of following fields:
* name - name of scheduled message job
* description - description of scheduled message job
* reportUuid - uuid of report from which data will be fetched needed for proper sending of SMSes
* cronExpression - expression which describes frequency with which SMSes will be sent. How to generate proper expression you can check here - https://www.freeformatter.com/cron-expression-generator-quartz.html.

_Example:_

```yaml
[
   {
      "name":"Raport number one",
      "description":"Description of raport number one",
      "reportUuid":"86792f05-38c4-462e-bab2-4985b8978e93",
      "cronExpression":"0 */15 * ? * *"
   },
   {
      "name":"Raport number two",
      "description":"Description of raport number two",
      "reportUuid":"66cd9ec0-4a20-11ed-b136-0242ac140002",
      "cronExpression":"0 0 0 * * ?"
   }
]
```

### sms.velocity-template.context.beans.map

The Global Parameter with a map of Spring beans which are added to all Apache Velocity contexts for all evaluations done in SMS module. Including, the default evaluation of automatic SMS response. The value is a comma separated list of entries, where each entry follows pattern: "<name>:<bean_name_or_class_name>", the bean is going to be available for usage in Velocity Templates under a 'name'.

_Example:_

patientService:patientService,cflPersonService:cflPersonService,messagesService:messages.messagingService,personService:personService,personDAO:personDAO,conceptDAO:conceptDAO,locationService:locationService

### visits.encounterDatetimeValidation

Used to control if encounter datetime should be validated. By default OpenMRS doesn't support adding encounter if its date isn't between visit start and end date. This GP can be used to turn off this default validation. When the value is set to false then the custom EnterHtmlFormFragment is used to override the encounter validation in emr api and additionally OpenMRS core encounter validator is overridden. Possible values: true, false.

_Example:_

false

### visits.extraSchedulingInformationEnabled

Used to determine if additional information (e.g. warning that visit will be scheduled on one of holiday day) should be visible when scheduling a visit.

_Example:_

true

### visits.isMissedVisitChangerShouldBeCreated

Used to determine if Missed Visits Status Changer task should be created during module startup. Changes will be applied the next time the module is restarted. If task already exists and GP value is false it will not remove task during next server restart - it has to be removed manually. Possible values: true, false

_Example:_

false

### visits.minimumVisitDelayToAutomaticallyMarkItAsMissed

The number of days after which missed visits should be automatically marked as missed.

_Example:_

1

### visits.outsideDateWindowInformationEnabled

Used to determine if additional information about falling outside the permitted visit date should be displayed

_Example:_

true

### visits.past-visits-limit

Determines number of past visits displayed on the patient dashboard visits widget.

_Example:_

5

### visits.shouldCreateFirstVisit

Determines whether first visit should be created automatically after patient registration.

_Example:_

true

### visits.shouldCreateFutureVisit

Determines whether future visits should be created automatically after updating visit to occurred status.

_Example:_

true

### visits.upcoming-visits-limit

Determines number of upcoming visits displayed on the patient dashboard visits widget.

_Example:_

10

### visits.visit-form-uris

The URI templates which leads to current visit form. The value of this property is a JSON map. The map allows to specify URIs based on the visit type. The key in the map could be visitTypeUuid or visitTypeName or 'default'. The value is a nested JSON map which could consists of 2 entries - 'create' and 'edit' URI templates. The template could consists of {{patientId}},{{encounterId}} and {{visitId}} variables which will be replaced if URLs are used. Note:
* If invalid URI is set, no form will be used
* If URI is no specified, the form from 'default' settings will be used
* If specific and default URIs are not defined, no form will be used

_Example:_

```yaml
{
  "Medicine refill": {
    "create": "/htmlformentryui/htmlform/enterHtmlFormWithStandardUi.page?patientId={{patientId}}&visitId={{visitId}}&formUuid=9819ecd1-bf3e-4258-80c7-881feb1cb638",
    "edit": "/htmlformentryui/htmlform/editHtmlFormWithStandardUi.page?patientId={{patientId}}&encounterId={{encounterId}}"
  },
  "Sputum collection": {
    "create": "/htmlformentryui/htmlform/enterHtmlFormWithStandardUi.page?patientId={{patientId}}&visitId={{visitId}}&formUuid=aa5f120a-04ec-11e3-8780-2b40bef9a44b",
    "edit": "/htmlformentryui/htmlform/editHtmlFormWithStandardUi.page?patientId={{patientId}}&encounterId={{encounterId}}"
  },
  "Facility Visit": {
    "create": "/htmlformentryui/htmlform/enterHtmlFormWithStandardUi.page?patientId={{patientId}}&visitId={{visitId}}&formUuid=k65f120a-04ec-11e3-8780-2b40bef9a44b",
    "edit": "/htmlformentryui/htmlform/editHtmlFormWithStandardUi.page?patientId={{patientId}}&encounterId={{encounterId}}"
  }
}
```

### visits.visit-times

Comma separated list of visit types used to schedule a visit.

_Example:_

Morning,Afternoon,Evening

### visits.visitTypesWithTimeWindow

Comma separated list of visit type uuids used to determine which should have time window defined.

_Example:_

329f34f8-3962-4acf-9ba0-ac7ab645e991,32dca5d9-a13d-4945-89f4-fdc91045054a,248b0b5f-afaa-4b71-8414-88b99bbb6482