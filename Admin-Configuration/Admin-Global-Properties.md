# Global Properties

## Table of contents

* [Introduction](#introduction)
* [Manage global properties](#manage-global-properties)
    * [cfl.supportedActorType / cfl.supportedActorType.actorPosition / cfl.supportedActorTypeName](#cfl-supportedactortype-cfl-supportedactortype-actorposition-cfl-supportedactortypename)
    * [cfl.person.attribute.identifier](#cfl-person-attribute-identifier)
    * [cfl.reportingui.reports](#cfl-reportingui-reports)
    * [cfl.person.identifier.source](#cfl-person-identifier-source)
    * [cfl.environment](#cfl-environment)
    * [security.allowedFailedLoginsBeforeLockout](#security-allowedfailedloginsbeforelockout)
    * [security.unlockAccountWaitingTime](#security-unlockaccountwaitingtime)
    * [cfl.captchaEnable](#cfl-captchaenable)
    * [google.recaptcha.secret.key](#google-recaptcha-secret-key)
    * [google.recaptcha.site.key](#google-recaptcha-site-key)
    * [google.recaptcha.max.failed.attempts](#google-recaptcha-max-failed-attempts)

## Introduction

OpenMRS allows administrators to set global properties (without restarting or recompiling the application), which are configuration variables that the administrator can set via "System Administration". To access, you need to click on "Manage Global Properties”. For accessing it from "Advanced Administration", click the "Advanced Settings” link in the "Maintenance” section. OpenMRS provides a way to add custom configuration in the form of key-value pairs.

More information about Global Properties in OpenMRS can be found [here](https://wiki.openmrs.org/pages/viewpage.action?pageId=17268820).

## Manage global properties

### cfl.supportedActorType / cfl.supportedActorType.actorPosition / cfl.supportedActorTypeName

These properties are responsible for Caregiver/Patient relationship. "cfl.supportedActorType” property should have the same uuid as Caregiver/Patient relationship. "cfl.supportedActorType.actorPosition” should have value "A” as the caregiver is on "A” side of the relationship. "cfl.supportedActorTypeName” should have value "Caregiver”.

To find a Caregiver/Caretaker relationship, you need to click "Manage Relationship Types” on "Advanced Administration" page in the Person section.

When clicking the link, details about this relationship should be presented. Both sides of the relationship are described (A is to B(Caregiver), B is to A), and the same uuid as in "cfl.supportedActorType” should be shown.

Removing the uuid from "cfl.supportedActorType” property results in not displaying information whether a patient is also a caregiver and a caregiver is also a patient on "Patient" and "Caregiver" dashboards respectively.

### cfl.person.attribute.identifier

This property is responsible for the Person Identifier that is displayed on the Caregiver Dashb-oard. It should be the same as Person Identifier on "Person Attribute Management" page. To get to the "Person Attribute Management" page, click on “Manage Person Attribute Types” in the Person Section of the "Advanced Administration" page.

[[/uploads/admin3.1.png]]

On the "Person Attribute Management" page you can see the Person Identifier link.

[[/uploads/admin3.2.png]]

When clicking on the link you should see the uuid which is the same as "cfl.person.attribute.identifier”. If its value is empty, the caregiver identifier on both Caregiver Overview and Caregiver Dashboard is not shown.

### cfl.reportingui.reports

This property is responsible for managing overview reports (Home Page -> Reports).

### cfl.person.identifier.source

This property is responsible for determining which identifier is shown as a caregiver id. In the Patient section of the "Advanced Administration" page, there is a "Manage Patient Identifier Sources" link. After clicking it, the "[Manage Patient Identifier Sources ](https://wiki.openmrs.org/display/docs/Administering+Patient+Identifiers)" page appears. When clicking the "Display” button near chosen identifier, it’s source page is displayed. The value from the "First Identifier Base” field is the one that should be put in "cfl.person.identifier.source” to make the chosen identifier appear.

### cfl.environment

This property is responsible for determining whether the CFL logo and message "Welcome to Connect for Life" should be shown on the login page or not. When value is set to 'Staging' (irrespective of case) the logo and welcome-message are hidden.

### security.allowedFailedLoginsBeforeLockout

This property is responsible for determining the maximum allowed number of failed logins. Once reached the user is locked out.

### security.unlockAccountWaitingTime

This property is responsible for determining the amount of time (in minutes) that the user has to wait to get his account unlocked after locking it due to multiple failed logins.

### cfl.captchaEnable

This property is responsible for determining whether captcha should appear on the login page or not.
**Note:** Enabling captcha without adding the global properties for the secret key and the site key will block everyone, including the admin, from logging in. Make sure this doesn't happen.

### google.recaptcha.secret.key

This property is responsible for storing the captcha secret key. Without this secret key, captcha will not work.
To obtain the secret key register the website on the Google Recaptcha website [https://www.google.com/recaptcha/admin](https://www.google.com/recaptcha/admin).

### google.recaptcha.site.key

This property is responsible for storing the captcha site key. Without this site key, captcha will not work.
To obtain the site key register the website on the Google Recaptcha website [https://www.google.com/recaptcha/admin](https://www.google.com/recaptcha/admin).

### google.recaptcha.max.failed.attempts

This property is responsible for determining the maximum allowed number of failed attempts in captcha. Once reached the maximum attempts the user's IP will get blocked for 4 hours.