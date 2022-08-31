# Registration

* [Introduction](#introduction)
    * [Add registration app](#add_registration_app)
    * [Display and configure fields](#display_and_configure_fields)
    * [How to configure 'fields' section](#how_to_configure_'fields'_section)
    * [Supported field types](#supported_field_types)
    * [Consent validation](#consent_validation)
    * [Patient identifiers](#patient_identifiers)

## Introduction

Both registerPatient and registerCaregiver apps are available from the "System Administration" page on the "Manage apps" page.

[[/uploads/reg24.png]]

Registration forms are built-in apps and are not customizable. To provide a changed registration form, the built-in app has to be stopped by the “stop” icon and a new app needs to be created.

[[/uploads/reg25.png]]

### Add registration app

At the top of "Managing Apps Definition" page, the user can find the “Add App Definition” button which allows to add a new, customizable app to the implementation.

[[/uploads/reg26.png]]

This button sends you to the page allowing to add a new app, in this case we added a new app for registration.

[[/uploads/reg27.png]]

In the definition field, json with the created app needs to be put, the app ID should be the same as the one provided in json definition (check the screenshot above).

Exemplary app definition json for patient registration:
```
{
   "id":"cflui.registerPatient",
   "description":"CFL UI",
   "order":0,
   "extensions":[
      {
         "id":"demoapp.homepageLink",
         "extensionPointId":"org.openmrs.cfl.homepageLink",
         "type":"link",
         "label":"Register Patient",
         "url":"owa/cfl/index.html#/register-patient",
         "icon":"cfl-register-patient",
         "requiredPrivilege":"Add Patients"
      }
   ],
   "config":{
      "steps":[
         {
            "label":"Name",
            "title":"Patient Demographics",
            "subtitle":"What's the patient's name?",
            "fields":[
               {
                  "name":"givenName",
                  "required":false
               },
               {
                  "name":"middleName",
                  "required":false
               },
               {
                  "name":"familyName"
               }
            ]
         },
         {
            "label":"Birthdate",
            "title":"Patient Demographics",
            "subtitle":"What's the patient's birth date? (Required)",
            "fields":[
               {
                  "name":"birthdate",
                  "required":false,
                  "type":"date"
               },
               {
                  "label":"Or",
                  "type":"separator"
               },
               {
                  "name":"birthdateYears",
                  "required":false,
                  "type":"number"
               },
               {
                  "name":"birthdateMonths",
                  "required":false,
                  "type":"number"
               }
            ]
         },
         {
            "label":"Gender",
            "title":"Patient Demographics",
            "subtitle":"What's the patient gender? (Required)",
            "fields":[
               {
                  "label":"Sex assigned at birth",
                  "type":"separator",
                  "class":"mb-1"
               },
               {
                  "name":"gender",
                  "required":false,
                  "type":"buttons",
                  "options":[
                     {
                        "label":"Male",
                        "value":"M"
                     },
                     {
                        "label":"Female",
                        "value":"F"
                     }
                  ]
               }
            ]
         },
         {
            "label":"Address",
            "title":"Patient Demographics",
            "subtitle":"What's the patient's address?",
            "columns":2,
            "fields":[
               {
                  "name":"address1",
                  "required":false
               },
               {
                  "name":"address2",
                  "required":false
               },
               {
                  "name":"cityVillage",
                  "required":false
               },
               {
                  "name":"stateProvince",
                  "required":false
               },
               {
                  "name":"country",
                  "required":false
               },
               {
                  "name":"postalCode",
                  "required":false
               }
            ]
         },
         {
            "label":"Language",
            "title":"Patient Demographics",
            "subtitle":"What language does the patient prefer?",
            "fields":[
               {
                  "name":"personLanguage",
                  "required":false,
                  "type":"select",
                  "options":[
                     "English",
                     "Spanish",
                     "French"
                  ],
                  "defaultOption":"Spanish"
               }
            ]
         },
         {
            "label":"Phone Number",
            "title":"Patient Demographics",
            "subtitle":"What's the patient's phone number?",
            "fields":[
               {
                  "name":"Telephone Number",
                  "required":false,
                  "type":"phone",
                  "defaultCountry":"PH"
               },
               {
                  "name":"Best contact time",
                  "type":"time",
                  "label":"Best Contact Time"
               }
            ]
         },
         {
            "label":"Patient Location",
            "title":"Patient Demographics",
            "subtitle":"What's the patient's location?",
            "fields":[
               {
                  "name":"LocationAttribute",
                  "label":"Patient Location",
                  "required":false,
                  "type":"select",
                  "optionSource":"locations"
               }
            ]
         },
         {
            "label":"Nationality",
            "title":"Patient Demographics",
            "subtitle":"What is the nationality of a patient?",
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
         },
         {
            "label":"Relatives",
            "title":"Patient Demographics",
            "subtitle":"Who is the patient related to?",
            "fields":[
               {
                  "name":"relatives",
                  "required":false,
                  "type":"relatives"
               }
            ]
         }
      ]
   }
}
```
In this json object the order, validation, type of fields (text fields, dropdowns, available options) and fields names in the form can be applied –and edited in any moment.

### Display and configure fields

The most important part of registration form is 'config' section. There we configure the steps and fields displayed in the form. "steps" property is an array of objects that describe what will be displayed in each section. 

Single 'step object' usually contains following fields:
* **label** - text displayed in the menu panel
* **title** - title header displayed in main section
* **subtitle** - text displayed under the header text
* **fields** - an array of config UI objects displayed in each section

_Example (with one step with empty fields):_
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

### How to configure 'fields' section

Each object in fields consist of few basic properties like:
* **name** - the name of property which is mapped into appropriate fields on the backend. It can be name of person attribute type or patient identifier type, name of gender or birthdate field etc. System will recognize how to map those fields and where to save values. 
* **label** - text displayed as a placeholder of input field and also after entering the value text displayed in left upper corner of input field
* **required** - determines if value is mandatory or not. Possible values: true or false. If not provided then false value will be used by default.
* **type** - type of input field e.g. buttons, select etc. Depending on field type there can be different additional config

### Supported field types

* **text** - renderers text inputs. This type need not be explicitly defined - text inputs will be rendered by default

_Example:_ 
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

[[/uploads/regForm1.png]]

* **buttons** - renderers buttons. Details of buttons we can configure with 'options' property. It is an array of objects where single object contain "label" and "value" properties. "label" determines what will be shown on UI, and "value" determines what will be saved on the backend.

_Example:_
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

[[/uploads/regForm2.png]]

* **date** - renderers date picker where we can select day, month and year. There is no specific additional configuration for this input type

_Example:_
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

[[/uploads/regForm3.png]]

* **number** - renderers input field where we can enter only number. We can type it manually or using up/down arrows
_
Example:_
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

[[/uploads/regForm4.png]]

* **select** - renderers dropdown with configured values. Values can be configured via 'options' property. We can also set value which will be prefilled by default using 'defaultOption' property.

_Example:_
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

[[/uploads/regForm5.png]]

Additional options for select input type:

-- instead of hardcoded values list in "options" property, we can also fetch data **from concept that includes set members**. To do this we have to add "optionSource" property with "concept" value and "optionUuid" property with UUID of appropriate concept.

_Example (country concept with list of countries):_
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

[[/uploads/regForm6.png]]

-- To populate the dropdown with locations configured in the system we have to only add "optionSource" property with "locations" value

_Example:_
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

* **time** - renderers time picker (hours 0-23, minutes 0-59). There is no specific additional configuration for this input type

_Example:_
```
"fields": [
  {
    "name":"Best contact time",
    "type":"time",
    "label": "Best Contact Time"
  }
]
```

[[/uploads/regForm7.png]]

* **phone** - renderers special input type where we can select country and then international phone number prefix and country flag will be prefilled automatically. Validation checks if phone number is provided in proper pattern (different pattern in each country). We can also set default country (2-characters country ISO code) for which flag and phone prefix will be shown automatically.

_Example:_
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

[[/uploads/regForm8.png]]

* **relatives** - special input type for defining relationships for being created patient. Values are fetched from relationship types configured in the system

_Example:_
```
"fields": [
  {
    "name": "relatives",
    "required": false,
    "type": "relatives"
  }
]
```

[[/uploads/regForm9.png]]

* **separator** - special input type that renderers "new line" with optional separator text. It just separates two components with new line.

_Example:_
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

[[/uploads/regForm10.png]]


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