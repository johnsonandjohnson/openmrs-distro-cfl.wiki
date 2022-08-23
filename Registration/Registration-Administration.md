# Registration

## Introduction

Both registerPatient and registerCaregiver apps are available from the "System Administration" page on the "Manage apps" page.

[[/uploads/reg24.png]]

Registration forms are built-in apps and are not customizable. To provide a changed registration form, the built-in app has to be stopped by the “stop” icon and a new app needs to be created.

[[/uploads/reg25.png]]

### Adding a new registration app

At the top of "Managing Apps Definition" page, the user can find the “Add App Definition” button which allows to add a new, customizable app to the implementation.

[[/uploads/reg26.png]]

This button sends you to the page allowing to add a new app, in this case we added a new app for registration.

[[/uploads/reg27.png]]

In the definition field, json with the created app needs to be put, the app ID should be the same as the one provided in json definition (check the screenshot above).

Exemplary app definition json for patient registration:

	{
		"id":"cfl.registerPatient2",
		"instanceOf":"registrationapp.registerPatient",
		"label":"CFL Register Patient app",
		"description":"Create a new Patient Record",
		"extensions":[
			{
				"id":"cfl.registrationapp.registerPatient.homepageLink",
				"extensionPointId":"org.openmrs.referenceapplication.homepageLink",
				"type":"link",
				"label":"CFL Register Patient 2",
				"url":"registrationapp/registerPatient.page?appId=cfl.registerPatient2",
				"icon":"icon-user",
				"order":1,
				"requiredPrivilege":"App: registrationapp.registerPatient"
			},
			{
				"id": "cfl.registrationSummary.includeFragments",
				"extensionPointId": "patientDashboard.includeFragments",
				"extensionParams": {
					"provider": "cfl",
					"fragment": "includeFragments/disableLegacyPatientEdit"
				}
			},
			{
				"id": "cfl.editPatientInfo",
				"extensionPointId": "patientDashboard.overallActions",
				"type": "link",
				"label": "cfl.editPatientInfo.label",
				"url": "registrationapp/editSection.page?patientId={{patient.patientId}}&sectionId=demographics&appId=cfl.registerPatient",
				"icon": "icon-pencil",
				"order": 2,
				"requiredPrivilege": "App: registrationapp.registerPatient"
			}
		],
		"config":{
			"afterCreatedUrl":"/coreapps/clinicianfacing/patient.page?patientId={{patientId}}",
			"allowUnknownPatients":false,
			"sections":[
				{
					"id":"demographics",
					"label":"Demographics",
					"questions":[
						{
							"legend": "Person.address",
							"fields": [{"type": "personAddress","label": "registrationapp.patient.address.question",
							"widget": {
								"providerName": "uicommons",
								"fragmentId": "field/personAddress"
							}
						}
					]
				},
				{
					"legend":"Language",
					"id":"languageLabel",
					"fields":[
						{
							"type":"personAttribute",
							"label":"Select language",
							"formFieldName":"personLanguage",
							"uuid":"ff34db58-c1f4-475b-8bac-30f26e251333",
							"widget":{
								"providerName":"uicommons",
								"fragmentId":"field/dropDown",
								"config":{
									"options":[
										{
											"label":"English",
											"value":"English"
										},
										{
											"label":"Marathi",
											"value":"Marathi"
										},
										{
											"label":"Hindi",
											"value":"English"
										}
									],
									"hideEmptyLabel":true,
									"expanded":false
								}
							},
							"cssClasses":[
								"required"
							]
						}
					]
				},
				{
					"legend":"registrationapp.patient.phone.label",
					"id":"phoneNumberLabel",
					"fields":[
						{
							"type":"personAttribute",
							"label":"registrationapp.patient.phone.question",
							"formFieldName":"phoneNumber",
							"uuid":"14d4f066-15f5-102d-96e4-000c29c2a5d7",
							"widget":{
								"providerName":"uicommons",
								"fragmentId":"field/text",
								"config":{
									"regex":"^([0-9]{10,13}|)$"
								}
							},
							"cssClasses":[
								"phone",
								"required",
								"regex"
							]
						}
					]
				},
				{
					"legend":"Patient Location ",
					"id":"patientLocationLabel",
					"fields":[
						{
							"type":"personAttribute",
							"label":"Select Location",
							"formFieldName":"locationId",
							"uuid":"bfdf8ed0-87e3-437e-897d-81434393a233",
							"widget":{
								"providerName":"locationbasedaccess",
								"fragmentId":"field/locations"
							},
							"cssClasses":[
								"required"
							]
						}
					]
				},
				{
					"legend":"Aadhar Number",
					"id":"AadharNumberLabel",
					"fields":[
						{
							"type":"patientIdentifier",
							"label":"Aadhar Number",
							"formFieldName":"Aadhar Number",
							"uuid":"4aa897a3-0b05-4ec9-8d70-a93a336be548",
							"widget":{
								"providerName":"uicommons",
								"fragmentId":"field/text"
							}
						}
					]
				},
				{
					"legend":"ART Number",
					"id":"ARTNumberLabel",
					"fields":[
						{
							"type":"patientIdentifier",
							"label":"ART Number",
							"formFieldName":"ART Number",
							"uuid":"2a4c3f45-405b-41ab-b6cd-f3c5ad2f5007",
							"widget":{
								"providerName":"uicommons",
								"fragmentId":"field/text"
							}
						}
					]
				},
				{
					"legend": "registrationapp.person.relationship.label",
					"header": "registrationapp.person.relationship.question",
					"fields": [
						{
							"type": "personRelationships",
							"widget": {
								"providerName": "cfl",
								"fragmentId": "field/personRelationship"
							}
						}
					]
				}
			]
		}
	]
	}
	
In this json object the order, validation, type of fields (text fields, dropdowns, available options) and fields names in the form can be applied –and edited in any moment.

### What fields can we display and how to configure them?

The most important part of registration form is 'config' section. There we configure the steps and fields displayed in the form. "Steps" property is an array of objects that describe what will be displayed in each section. 

Single 'step object' usually contains following fields:
* label - text displayed in the menu panel
* title - title header displayed in main section
* subtitle - text displayed under the header text
* fields - an array of config UI objects displayed in each section

Example (with one step with empty fields):
``` 
"config": {
    "steps": [
      {
        "label": "Name",
        "title": "Patient Demographics",
        "subtitle": "What's the patient's name?",
        "fields": [
			
        ]
      }
	]
}
```

### How to configure 'fields' section? 

Each object in fields consist of few basic properties like:
* name - the name of property which is mapped into appropriate fields on the backend. It can be name of person attribute type or patient identifier type, name of gender or birthdate field etc. System will recognize how to map those fields and where to save values. 
* label - text displayed as a placeholder of input field and also after entering the value text displayed in left upper corner of input field
* required - determines if value is mandatory or not. Possible values: true or false. If not provided then false value will be used by default.
* type - type of input field e.g. buttons, select etc. Depending on field type there can be different additional config

### Supported field types: 

* text - renderers text inputs. This type need not be explicitly defined - text inputs will be rendered by default
Example: 
```      
    "fields": [
      {
        "name": "givenName",
        "label": "Given Name",
        "required": true
      },
      {
        "name": "middleName",
        "label": "Middle Name"
        "required": false
      },
      {
        "name": "familyName",
        "label": "Family Name"
      }
    ]
```
//screenshot regForm1

* buttons - renderers buttons. Details of buttons we can configure with 'options' property. It is an array of objects where single object contain "label" and "value" properties. "label" determines what will be shown on UI, and "value" determines what will be saved on the backend.
Example:
```
    "fields": [
      {
        "name": "gender",
        "required": true,
        "type": "buttons",
        "options": [
          {
            "label": "Male",
            "value": "M"
          },
          {
            "label": "Female",
            "value": "F"
          }
        ]
      }
    ]
```
//screenshot regForm2

* date - renderers date picker where we can select day, month and year. There is no specific additional configuration for this input type
Example:
```
"fields": [
  {
    "name": "birthdate",
    "label": "Birthdate",
    "required": true,
    "type": "date"
  }
]
```
//screenshot regForm3

* number - renderers input field where we can enter only number. We can type it manually or using up/down arrows
Example:
```
"fields": [
  {
    "name": "birthdateMonths",
    "label": "Estimated months",
    "required": false,
    "type": "number"
  }
]
```
//screenshot regForm4

* select - renderers dropdown with configured values. Values can be configured via 'options' property. We can also set value which will be prefilled by default using 'defaultOption' property.
Example:
```
    "fields": [
      {
        "name": "Nationality",
        "label": "Nationality",
        "required": true,
        "type": "select",
        "options": [
          "English",
          "Spanish",
          "French"
        ],
        "defaultOption":"Spanish"
      }
    ]
```
//screenshot regForm5

Additional options for select input type:
    - instead of hardcoded values list in "options" property, we can also fetch data from concept that includes set members. To do this we have to add "optionSource" property with "concept" value and "optionUuid" property with UUID of appropriate concept.
    Example: (country concept with list of countries)
    ```
    "fields":[
       {
          "name":"Nationality",
          "label":"Nationality",
          "required":false,
          "type":"select",
          "defaultOption":"Belgium",
          "optionSource":"concept",
          "optionUuid":"165657AAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"
       }
    ]
```
//screenshot regForm6
    - To populate the dropdown with locations configured in the system we have to only add "optionSource" property with "locations" value
    Example:
    ```
        "fields": [
        	{
            	"name": "LocationAttribute",
            	"label": "Patient Location",
            	"required": false,
            	"type": "select",
            	"optionSource": "locations"
        	}
        ]
    ```

* time - renderers time picker (hours 0-23, minutes 0-59). There is no specific additional configuration for this input type
Example:
```
        "fields": [
          {
            "name":"Best contact time",
            "type":"time",
            "label": "Best Contact Time"
          }
        ]
```
//screenshot regForm7

* phone - renderers special input type where we can select country and then international phone number prefix and country flag will be prefilled automatically. Validation checks if phone number is provided in proper pattern (different pattern in each country). We can also set default country (2-characters country ISO code) for which flag and phone prefix will be shown automatically.
Example:
```
    "fields": [
      {
        "name": "Telephone Number",
        "required": true,
        "type": "phone",
        "defaultCountry": "PH"
      }
    ]
```
//screenshot regForm8

* relatives - special input type for defining relationships for being created patient. Values are fetched from relationship types configured in the system
Example:
```
    "fields": [
      {
        "name": "relatives",
        "required": false,
        "type": "relatives"
      }
    ]
```
//screenshot regForm9

* separator - special input type that renderers "new line" with optional separator text. It just separates two components with new line.
Example:
```
    "fields": [
      {
        "name": "birthdate",
        "required": true,
        "type": "date"
      },
      **{
        "label": "Or",
        "type": "separator"
      }**,
      {
        "name": "birthdateYears",
        "required": false,
        "type": "number"
      }
    ]
```
//screenshot regForm10


### Consent validation

Consent validation is activated by default, but by the suitable global property it can be turned off.

To access the global property, click “Manage Global Properties” button on the admin panel.

[[/uploads/reg28.png]]

Next, find “message.consent.validation” on the list and click the "pen" icon in the property’s row.

[[/uploads/reg29.png]]

On the edit global property page change the value from “true” to “false” and save it. This action will remove consent validation for both patient and caregiver.

### Patient identifiers

Some sections of the registration form allow adding identifiers to the patient profile.

To connect the desired fields with the identifier, the UUID needs to be included in the part of the app definition json referring to the identifier.

For example, Aadhar number includes UUID for this identifier.

	{
		"legend":"Aadhar Number",
		"id":"AadharNumberLabel",
		"fields":[
			{
				"type":"patientIdentifier",
				"label":"Aadhar Number",
				"formFieldName":"Aadhar Number",
				"uuid":"4aa897a3-0b05-4ec9-8d70-a93a336be548",
				"widget":{
					"providerName":"uicommons",
					"fragmentId":"field/text"
				}
			}
		]
	},
	
	
Managing patients identifiers is available from the Advanced Administration page in patients' section.

[[/uploads/reg29.1.png]]

[[/uploads/reg30.png]]

Manage Identifier Types page consists of a list of created identifier types that can be used in the OpenMRS implementation. This page allows creating a new identifier type as well.

Mentioned Aadhar number is implemented with regex format. UUID for this patient identifier is marked on the screenshot below.

[[/uploads/reg31.png]]