# Patient Flags Overview

## Table of contents

* [Introduction](#introduction)
* [App Definition](#app-definition)
* [How to configure displayed columns](#how-to-configure-displayed-columns)

## Introduction

The Patient Flags Overview page allows searching patients tagged by a specific flag.

## App Definition

App definition for patient flags overview page must be named **cfl.patientFlagsOverview**

Definition of app is as follows:

        {
            "id": "cfl.patientFlagsOverview",
            "label": "Patient Flags Overview",
            "description": "Patient Flags Overview",
            "extensions": [
              {
                "id": "cfl.patientFlagsOverview",
                "extensionPointId": "org.openmrs.cfl.homepageLink",
                "type": "link",
                "order": 5,
                "label": "Patient Flags Overview",
                "url": "owa/cfl/index.html#/patient-flags-overview",
                "icon": "icon-calendar"
              }
            ],
            "config": {
               "tableColumns": {
                 "Identifier":"patientIdentifier",
                 "Name":"patientName",
                 "Phone number":"phoneNumber",
                 "Status":"patientStatus",
                 "Gender":"gender"
                }
            }
        }
  
## How to configure displayed columns

We can define which columns we want to display on patient flags overview page. There is 5 predefined values/columns we can display: patient identifier, patient name, patient phone number, patient status and gender. Each of these values has own valid alias that must be used in configuration if we want to display such value. 

These aliases are: **patientIdentifier**, **patientName**, **phoneNumber**, **patientStatus**, **gender**

We can also define labels which we will be displayed in header cells of table. Labels can be whatever we want. Whole configuration of table columns must be included in the same app definition (cfl.patientFlagsOverview) in '_config_' -> '_tableColumns_' section. Each column definiton consist of colon separated label text and columns alias e.g. "Identifier":"patientIdentifier"

The example of whole app definition with configured all possible columns:

        {
            "id": "cfl.patientFlagsOverview",
            "label": "Patient Flags Overview",
            "description": "Patient Flags Overview",
            "extensions": [
              {
                "id": "cfl.patientFlagsOverview",
                "extensionPointId": "org.openmrs.cfl.homepageLink",
                "type": "link",
                "order": 5,
                "label": "Patient Flags Overview",
                "url": "owa/cfl/index.html#/patient-flags-overview",
                "icon": "icon-calendar"
              }
            ]
        }
  
  If 'tableColumns' section is not configured then all columns will be displayed by default.