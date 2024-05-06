# Visits

## Table of contents

* [Introduction](#introduction)
* [Visit types](#visit-types)
    * [Add visit type](#add-visit-type)
    * [Edit visit type](#edit-visit-type)
    * [Retire visit type](#retire-visit-type)
    * [Delete visit type](#delete-visit-type)
* [Visit times](#visit-times)
* [Visit locations](#visit-locations)
* [Visit statuses](#visit-statuses)
    * [Global properties for visit statuses customization](#global-properties-for-visit-statuses-customization)
* [Visit notes availability](#visit-notes-availability)
* [Actual date validation](#actual-date-validation)
* [Enabling non-coded diagnoses](#enabling-non-coded-diagnoses)
* [Medication list](#medication-list)
* [Displaying extra information during (re)scheduling visit](#displaying-extra-information-during-re-scheduling-visit)

## Introduction

The visits module is used to keep track of all scheduled, occurred and missed visits of each patient.

This module can be found [here](https://github.com/johnsonandjohnson/openmrs-module-visits).

## Visit types

### Add visit type

The "Visit Types" can be added per implementation by the application administrator. To achieve this click on the "Manage Visit Types" link in the "Visits" section on the "Advanced Administration" page.

[[/uploads/vis5.1.png]]

On this page a list of active and retired visit types is available. Click on the "Add Visit Type" button to create a new visit type.

[[/uploads/vis5.2.png]]

To create a new visit type, name and optionally description need to be provided. Saved visit types will be displayed in the current visit types list.

[[/uploads/vis5.3.png]]

Created visit types will be accessible on the visit type dropdowns on the scheduling and editing visit pages in visits module available on general actions panel on patient’s dashboard. Documentation regarding creating a visit form is available [here](https://wiki.openmrs.org/display/docs/Html+Form+Entry+Module).

### Edit visit type

To edit the visit type the application administrator needs to click the "Name" of the visit type that needs changes. On this page, the application administrator can edit the "Name" and the "Description" of the "Visit type".

[[/uploads/vis5.4.png]]

Edited visit types will be accessible on the visit type dropdowns on the scheduling and editing visit pages in visits module available on general actions panel on patient’s dashboard.

### Retire visit type

On the editing visit type page, the application administrator can retire visit types. This means that those visit types won’t be available on schedule/edit visit pages for patients.

[[/uploads/vis5.5.png]]

Retired visit types are displayed on the "Visit Type Management" page, but the name of this type is crossed out.

[[/uploads/vis5.6.png]]

Retired visit types can be unretired on the editing visit type page.

[[/uploads/vis5.7.png]]

### Delete visit type

Visit types can be deleted from the system on the editing visit type page. This means complete removal of the visit type and its form.

Deleted visit types won’t be displayed on the "Visit Type Management" page nor scheduling/editing visit pages for patients.

**Note:** A visit type cannot be deleted if it is selected for any past visits. Error “This object is being referenced and cannot be deleted forever“ will be shown in the UI screen.

## Visit times

The default available visit times consist of:
* Morning
* Afternoon
* Evening

Dropdown options for visit times can be edited by the global property [visits.visit-times](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#visitsvisit-times).
	
[[/uploads/vis5.8.png]]

The effect:

[[/uploads/vis5.9.png]]

## Visit locations

The "Visit locations" available on the dropdown on scheduling and editing visit pages for patients are configured by adding visit tag to desired location. To acquire this, the application administrator needs to click the link “Manage Locations” in the "Locations" section on the "Advanced Administration" page.

[[/uploads/vis5.10.png]]

On the displayed locations list, the application administrator needs to click the name of the desired location and on the editing location page, check the “Visit location” checkbox.

[[/uploads/vis5.11.png]]

All of the locations tagged this way will be available on the scheduling and editing visit pages for patient.

## Visit statuses

The default visit statuses available consist of:
* Scheduled
* Occurred
* Missed

The list of statuses can be edited by the global property “visits.visit-statuses”. The value includes a comma-separated list of statuses. Note that for a newly created visit, the first status on the list is displayed.

Exemplary value input:

	Scheduled,Occurred,Missed
	
[[/uploads/vis5.12.png]]

Statuses provided for this global property are used on the "Managing visits" page, editing visit page and on visits widget on the patient dashboard.

### Global properties for visit statuses customization

Below the list of global properties that need to be edited to change the desired status appearance.

| Name | Description | Global properties |
| --- | --- | --- |
| Missed| By default, if visit note for scheduled visit was not filled 1 day after the planned date, the status will change to "Missed". | “visits.visit-statuses”; “visits.statusOfMissedVisit” |
| Occurred | By default, if visit note for scheduled visit was filled, the status will change to Occurred. | “visits.visit-statuses”; “visits.statusOfOccurredVisit”|
| Ended | By default, the status of ended visit will change to Occurred. | “visits.visit-statuses"; “visits.statusesEndingVisit” |

**Note:** The status name needs to be implemented in both global properties above, in the same spelling for this feature to work.

To change the amount of days to mark a visit as missed, the value of the global property “visits.minimumVisitDelayToAutomaticallyMarkItAsMissed” needs to be changed. The input should consist of integers, for example: 

	5
	
## Visit notes availability

To enable visit notes availability (stethoscope icon on the manage visit page for patient), the right global properties should be set.

[[/uploads/vis5.13.png]]

The first global property, “visits.visit-form-uri", should have a value with the URI leading to current visit form, which consists of patient and visit uuid.

Exemplary value input for “visits.visit-form-uri" global property:

	/htmlformentryui/htmlform/enterHtmlFormWithStandardUi.page?patientId={{patientId}}&visitId={{visitId}}&definitionUiResource=referenceapplication:htmlforms/simpleVisitNote.xml
	
The second global property, “visits.visit-form-uris“, should be implemented with the URI templates leading to current visit form. The value of this property is a JSON map. This map allows to specify URIs based on the visit type. 

The key in the map could be visitTypeUuid or visitTypeName or 'default'. The value is a nested JSON map which could consists of 2 entries -'create' and 'edit' URI templates. The template could consist of {{patientId}},{{encounterId}} and {{visitId}} variables which will be replaced if URLs are used. 

**Note:** 
* If invalid URI is set, no form will be used
* If URI is not specified, the form from 'default' settings will be used
* If specific and default URIs are not defined, no form will be used

Exemplary input for “visits.visit-form-uris“ global property:

	{'Medicine refill':{'create':'/htmlformentryui/htmlform/enterHtmlFormWithStandardUi.page?patientId={{patientId}}&visitId={{visitId}}&definitionUiResource=cfl:htmlforms/cfl-medicine-refill.xml'},'Sputum collection':{'create':'/htmlformentryui/htmlform/enterHtmlFormWithStandardUi.page?patientId={{patientId}}&visitId={{visitId}}&definitionUiResource=cfl:htmlforms/cfl-sputum-visit-note.xml'},'default':{'create':'/htmlformentryui/htmlform/enterHtmlFormWithStandardUi.page?patientId={{patientId}}&visitId={{visitId}}&definitionUiResource=cfl:htmlforms/cfl-visit-note.xml','edit':'/htmlformentryui/htmlform/editHtmlFormWithStandardUi.page?patientId={{patientId}}&encounterId={{encounterId}}'}}
	
## Actual date validation

By default, the actual visit date on visit note page cannot be set in the past. This validation can be turned off by changing the global property [visits.encounterDatetimeValidation](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#visitsencounterDatetimeValidation) from “true” to “false”.

## Enabling non-coded diagnoses

To enable providing non-coded diagnoses on the follow-up visit note, the UUID of non-coded concept needs to be provided into the global property “conditionList.nonCodedUuid”.

Exemplary UUID of non-coded concept:

	5622AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
	
## Medication list

The medication list available from the dropdown on the "Medicine refill visit note" can be customizable by the concept. For further information please check [concepts documentation](https://wiki.openmrs.org/display/docs/Administering+Concepts).

## Displaying extra information during (re)scheduling visit

When we schedule a new or reschedule an existing visit we fill in the form, save the visit and the visit is created/updated right away. Connect for Life™ also provides an additional feature for displaying some extra information during (re)scheduling a visit. The extra information will indicate when the preceding visit and the next visit is planned, if the (re)scheduled visit date is on a day the clinic is closed for visits and if the (re)scheduled visit date is already assigned to exisiting visit. To enable this feature set the value of [visits.extraSchedulingInformationEnabled](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#visitsextraSchedulingInformationEnabled) global property to true. 

When we (re)schedule a visit, we will get a new pop-up with extra information. For each visit we will see the following message:

**The visit will be saved on /weekday/, /date/**., for example: 

**The visit will be saved on Friday, 28 Oct 2022.**

If the visit has a preceding and a next visit we will see:

**The preceding visit is planned /X/ day(s) before, while the next visit is planned /Y/ day(s) after the visit.**, for example: 

**The preceding visit is planned 3 day(s) before, while the next visit is planned 10 day(s) after the visit.** 

If no preceding or next visit is available, this part of the message will be skipped.

If the visit is (re)scheduled on a day the clinic is closed for visits, the message: **The visit will be saved on /weekday/, /date/.** will be displayed in red.

If the (re)scheduled visit date is duplicated, we will see:

**The visit will be saved on /weekday/, /date/.**  
**Another visit already exists on this date.**

for example:

**The visit will be saved on Friday, 28 Oct 2022.**  
**Another visit already exists on this date.**  
and if the duplicated visit date is on a day when clinic is closed for visits, whole message will be displayed in red.

How to configure the days a clinic is closed for visits?

During creating/editing a location you can configure weekdays or specific dates when clinic is closed.

Example of a message:

[[/uploads/visitSchedule1.png]]