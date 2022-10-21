# Reports

## Table of contents

* [Configure reports via report definition](#configure-reports-via-report-definition)
    * [Introduction report definitions](#introduction-report-definitions)
    * [Create dataset](#create-dataset)
    * [Create report](#create-report)
    * [Configure reports in UI](#configure-reports-in-ui)
        * [Introduction apps](#introduction-apps)
        * [Define structure](#define-structure)
        * [Define report](#define-report)
    * [Excel templates](#excel-templates)
        * [Configuration in OpenMRS](#configuration-in-openmrs)
        * [Configuration of the Excel file](#configuration-of-the-excel-file)
            * [Dynamic pivot tables and charts](#dynamic-pivot-tables-and-charts)
            * [Table range in pivot table](#table-range-in-pivot-table)
            * [Slicers and timelines](#slicers-and-timelines)
* [Roles and Privileges](#roles-and-privileges)

## Configure reports via report definition

### Introduction report definitions

The reporting administration can be found using the following path from the home page:
System Administration -> Advanced Administration -> Manage Report Definitions.

[[/uploads/Reports_Nav1.png]]

### Create dataset

Go to "Data Set Definitions". Here you can use the datasets that already defined for you and continue on those tables for the reports or build a new one. To create a new dataset, the best way is to create an SQL dataset and write the SQL that would retrieve the data that you want from the database. The database model and tables are similar to the standard OpenMRS model as well as the relationships between the tables. It is recommended to use MySQL workbence (or another database UI tool) to first explore and create your query there and then copy/paste the query in OpenMRS.

[[/uploads/Reports_Nav2.png]]

### Create report

Go to "Report Administration". Here you can edit or create new reports that use the defined datasets in OpenMRS. The report will use the output of the dataset as input and depending on the format you choose, will render it in that format. Choose "Custom Report (Advanced)".

[[/uploads/Reports_Nav3.png]]

Define the "Name" and a "Description" of the report and click "Submit".

First select the dataset(s) you want to work on by adding a dataset of OpenMRS (like the one you created above).

[[/uploads/Reports_Nav4.png]]

Then choose the format you need. If you just need an export of the dataset, you can choose "CSV" or "Excel (Default)" and the report will generate the full dataset in that format. If this is enough, you can save the report and immedialy go to "(Configure Reports in UI)(#configure-reports-in-ui)". If you want to use an Excel template, go to "(Excel Templates)(#excel-templates)"

[[/uploads/Reports_Nav5.png]]

### Configure reports in UI

#### Introduction apps

The reporting administration can be found using the following path from the home page:
System Administration -> Manage Apps -> cfl.reportingui.reports -> edit

[[/uploads/Reports_UI1.png]]

This will open the JSON file that defines the UI.

#### Define structure

The first part of the JSON defines the structure of the UI. Here you can see that two categories will be created "overview" and "dataexports".

[[/uploads/Reports_UI2.png]]

[[/uploads/Reports_UI3.png]]

#### Define report

To add or edit a new report in the UI, you need to define in which category/structure it needs to be  as well as the name of the report and the report ID.

[[/uploads/Reports_UI4.png]]

To get the report ID of a report, you can go to report administration and click the pencil icon to edit.

[[/uploads/Reports_UI5.png]]

In the URL link you can find the report ID.

[[/uploads/Reports_UI6.png]]

### Excel templates

#### Configuration in OpenMRS

If you selection Excel Template, you have more options to configure beside the name of the report. You also need an Excel file that will be used as template for the data and define how the data should be exported to that Excel file.

The Excel template line is where you need to put your Excel. You can also download the current one by click on the name and it will download the current Excel being used. If you want to upload a new one, press "Change" and browse to your new Excel file.

In the repeating section you need to define where in the Excel the data will be written to and which dataset needs to be used. Use the dataset name that you selected. In the picture below, the data will be written on sheet 2 of the Excel starting from row 2 and use the "DoseEvolution" dataset.

[[/uploads/Reports_Nav6.png]]

[[/uploads/Reports_Nav7.png]]

#### Configuration of the Excel file

You need to define where OpenMRS needs to put the data from the query, you can do this in Excel with referencing the specific OpenMRS dataset followed by the column name after a “.”. OpenMRS will start the output of the values for that column on that cell. The references can be found in the data sheet of the Excel template.

In the case below, the field "Report date", will be mapped to column A and will start from row 2. "Report date" is a field that exists in the dataset that you defined in OpenMRS.

[[/uploads/Reports_Nav8.png]]

##### Dynamic pivot tables and charts

To make the pivot table and charts in your Excel dynamic, we need to define the input range of the data to be used in tables and charts. To avoid blanks in the table or having to set the range fixed. We use a dynamic range based on a formula to create the input table. In the reports, this table is stored as “PivData” and can be viewed in the formula pane under defined names. PivData is defined as =OFFSET(Data!$A$1;0;0;COUNTA(Data!$I:$I);12).
It counts the number of rows in column I that are not empty and uses that to define the number of rows. It starts from A1 and selects the first 12 columns starting from A1 (the “12” in the formula) and goes the defined number of rows done based on the count.

[[/uploads/Reports_Nav9.png]]

##### Table range in pivot table

We use the table range in the pivot table to get the functionalities of the pivot table for the visuals. This allows us to have a slicers and timelines. All the PivotTables and PivotCharts in the Excel file use the same table range created by the formula so any changes will be available for all.

##### Slicers and timelines

Once we have the data we can add slicers and timelines. Slicers and timelines can be added to PivotTables and PivotCharts. They will make it possible for the user to filter and defilter data in a user friendly way. After adding the slicer and timeline, you can do some formatting by selecting the slicer and go to the specific slicer pane.

[[/uploads/Reports_Nav10.png]]

## Roles and Privileges

For each report, the admin needs to define which roles can access these reports in the report definition. This configuration is done in the reportingUI.app definition. Per report and report section header can be assigned to different roles so that granular access can be given.

[[/uploads/UserReport_Nav7.png]]

Roles and Privileges can be created in the advanced administration page, where you can group certain privileges levels into one role and create privileges depending on the different reporting needs.

[[/uploads/UserReport_Nav8.png]]