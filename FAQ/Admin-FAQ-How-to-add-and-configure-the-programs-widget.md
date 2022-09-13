# How to add and configure the programs widget

## Table of contents

* [Introduction](#introduction)
* [Configuration](#configuration)

## Introduction

The Programs widget is displayed on the patient's dashboard. The widget displays all available programs in our system to which
the patient can be enrolled. It can be enabled, disabled, edited or deleted via the related app definition (System Administration -> Manage Apps).  

If the patient is not enrolled to a program yet, then next to the program name the "Enroll" button will be visible. After clicking this button the user is redirected to the appropriate program form.

If the patient is already enrolled to the program and the patient program is still active, then next to the program name two icons will be visible. The "Pencil" icon to edit the details of the program and the "Cross" icon to discontinue the program.

Apart from these two icons, if the patient has an active program, a label with start date and 'Current' text will be visible e.g.
20.Jan.2022 - Current. If patient's program is completed, then a label with start and stop date and a pencil icon are visible. On clicking the pencil icon, the user is redirected to the program form where treatment history is available. When the user adds a new treatment for a patient then the program is re-activated.

## Configuration

1. Add new program to the system
    * Go to  System Administration -> Advanced Administration -> Manage Programs -> Add a new program
    * Fill in the required fields (name of the program will be needed in one of the next steps) and click "Save"
2. Add proper "App Definition"
    * Go to System Administration -> Manage Apps -> Add App Definition
    * Fill in App ID and Definition fields. Example below:
        * App ID: ```cfl.programsWidget```
        * Definition:
```
{
   "id":"cfl.programsWidget",
   "instanceOf":"coreapps.template.dashboardWidget",
   "description":"Programs widget",
   "order":3,
   "extensions":[
      {
         "id":"cfl.programsWidget",
         "extensionPointId":"patientDashboard.firstColumnFragments",
         "extensionParams":{
            "provider":"cfl",
            "fragment":"dashboardwidgets/program",
            "fragmentConfig":{
               "icon":"icon-stethoscope",
               "label":"Programs widget",
               "programMapList":[
                  {
                     "name":"Program_1_Name",
                     "programFormUuid":"c1ca8706-dc62-4c8c-939f-92ae833079bc",
                     "discontinuationFormUuid":"eb9e853b-876d-4197-8538-f87c6f69051e",
                     "enterModeOnly":true
                  },
                  {
                     "name":"Program_2_Name",
                     "programFormUuid":"ad796f8c-b966-11eb-9ad8-0242ac120002",
                     "discontinuationFormUuid":"39258edb-92c5-11eb-bf66-0242ac120002",
                     "enterModeOnly":false
                  }
               ]
            }
         }
      }
   ]
}
```

The most important part of above configuration is 'programMapList' section. There are four properties:

* **name** - the name of a program we added in point 1
* **programFormUuid** - the uuid of the form related to the program (This uuid is available at the beginning of the related html form)
* **discontinuationFormUuid** - the uuid of form related to the discontinuation program
* **enterModeOnly** - after enrolling the patient to the program there is an option to edit the form from patient dashboard by clicking the pencil icon. This flag determines if the user is redirected to the form in "Enter" or "Edit" mode. Default behaviour should be redirecting the user to the form in "Edit" mode, but because of some specific requirements it is also possible to redirect to "Enter" mode.

If we add a new program to the application we have to update this app definition by simply adding configuration for the new program:
```
{
   "name":"New_program_name",
   "programFormUuid":"Uuid_of_form_related_to_the_new_program",
   "discontinuationFormUuid":"Uuid_of_form_related_to_the_new_discontinuation_program"
 }
```

**Additional notes**:
1. If we add a new program, then the programs widget app definition must be updated with the new configuration of the newly added program, otherwise patient's dashboard page will not load successfully.
2. Each program should consist of two forms: the main program form and the form for program discontinuation.
3. Always make sure that related forms are properly implemented, especially when it comes to all uuid values:
    * **programFormUuid** and **discontinuationFormUuid** from configuration point to the form uuids (not htmlform uuids!)
    * The program form (htmlform in this case) must have the **enrollInProgram** tag in its implementation that points to the program uuid (without this tag the patient will not be enrolled to the program)
    * The discontinuation form (htmlform in this case) must have the **completeProgram** tag in its implementation that points to the program uuid (without this tag the patient program will not be completed)
    * The beginning of each htmlform has the **htmlform** tag which includes formUuid, formName, formEncounterType, formVersion (make sure there are correct values set)