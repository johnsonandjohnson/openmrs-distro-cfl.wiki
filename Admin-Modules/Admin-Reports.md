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
* [Data Visualization](#data-visualization)
    * [Uuid of the report](#uuid-of-the-report)
    * [Create Global Properties](#create-global-properties)
    * [Add Data Visualization links to Metadata Apps configuration](#add-data-visualization-links-to-metadata-apps-configuration)
    * [Manage Data Visualization Configuration](#manage-data-visualization-configuration)
        * [An example of a line chart configuration](#an-example-of-a-line-chart-configuration)
        * [An example of a bar chart configuration](#an-example-of-a-bar-chart-configuration)
    * [Manage Data Visualization](#manage-data-visualization)
        * [An example of data visualization in a line chart](#an-example-of-data-visualization-in-a-line-chart)
        * [An example of data visualization in a bar chart](#an-example-of-data-visualization-in-a-bar-chart)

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

## Data visualization

### Uuid of the report
To configure the report for data visualization, you need to know the report's uuid.

1. The reporting administration can be found using the following path from the home page:
System Administration -> Advanced Administration -> Manage Report Definitions section -> Report Administration link.

	[[/uploads/Reports_Nav1.png]]

2. Select the previously created report and click the edit icon.

	[[/uploads/Edit_Report_Administration.png]]

3. The report's uuid will be in the url.

### Create Global Properties

Create global property named cflui.reportsForDataVisualizationConfiguration.uuid.list that contain the report uuids that you want to configure for data visualization.

1. From Home page enter System Administration.

	[[/uploads/System_Administration.png]]

2. Then enter Manage Global Properties.

	[[/uploads/Manage_Global_Properties.png]]

3. Search for cflui.reportsForDataVisualizationConfiguration.uuid.list if such global property already exists. If such global property exist, edit it by clicking on the pencil icon. If it doesn't exist, click the Add New Global Property button at the top of the page.

4. The global property name should be exactly cflui.reportsForDataVisualizationConfiguration.uuid.list.

5. The description is optional.

6. Value should contain the report uuids.

	[[/uploads/Add_New_Global_Property_reportsForDataVisualizationConfiguration.png]]

7. Click Save button.
 
### Add Data Visualization links to Metadata Apps configuration

Links to data visualization and data visualization configuration should be on the Configure Metadata page in the CFL section.

1. From Home page enter System Administration.

	[[/uploads/System_Administration.png]]

2. Then enter Manage Apps.

	[[/uploads/Manage_Apps.png]]

3. Find cflui.configureMetadataApps and edit it by clicking the pencil icon.

	[[/uploads/Configure_Metadata_Apps.png]]

4. Inside "Extentions" add two links:

    * First for manage data visualization configuration

    ```sql
    {
        "id": "cflUi.dataVisualizationConfiguration",
        "extensionPointId": "org.openmrs.module.adminui.adminLinks",
        "type": "link",
        "label": "Manage Data Visualization Configuration",
        "url": "owa/cfl-ui/index.html#/data-visualization-configuration",
        "extensionParams": {
            "group": "cflUi.adminGroup"
        }
    }
    ```

    * Second for manage data visualization page

    ```sql
    {
        "id": "cflUi.dataVisualization",
        "extensionPointId": "org.openmrs.module.adminui.adminLinks",
        "type": "link",
        "label": "Manage Data Visualization",
        "url": "owa/cfl-ui/index.html#/data-visualization",
        "extensionParams": {
            "group": "cflUi.adminGroup"
        }
    }
    ```

    [[/uploads/Edit_App_Definition_for_Data_Visualization.png]]

5. Click Save button.
 
### Manage Data Visualization Configuration

Manage Data Visualization Configuration page is used to configure selected reports. It is not necessary to configure all of the provided reports in global property cflui.reportsForDataVisualizationConfiguration.uuid.list, but at least one report should be properly configured to be able to see the result on the Manage Data Visualization page.

1. From Home page enter Configure Metadata.

	[[/uploads/Configure_Metadata.png]]

2. Then enter Manage Data Visualization Configuration in CFL section.

	[[/uploads/Configure_Metadata_CFL_Section.png]]

3. First, select the report you want to configure.

	[[/uploads/Select_Report_Data_Visualization_Configuration.png]]

4. Click the expand button to see details.

5. Chart title is pre-filled by default and is the same as report name. It is possible to change it.

6. Chart type selectable from Bar or Line Chart.

7. X-Axis, Y-Axis, Legend select with options corresponding to the name of columns in the database for a given report.

8. Chart description, pre-filled by default if provided on the Home -> System Administration -> Advanced Administration -> Manage Report Definitions -> Report Administration page, the ability to change to another, the only optional field that may be empty.

9. Inputs with margins and colors, pre-filled with the possibility of changing.

10. The add new report button creates a new, empty section for the next report to select and configure.

11. Blank or incomplete report cannot be saved.

12. The return button takes you to the previous page without saving your configuration.

13. The save button saves the configuration if all fields except the description are filled, otherwise an error message appears and empty fields are highlighted.

#### An example of a line chart configuration

[[/uploads/Line_Chart_Configuration_Example.png]]

#### An example of a bar chart configuration

[[/uploads/Bar_Chart_Configuration_Example.png]]

### Manage Data Visualization

The Manage Data Visualization page maps the configuration of your reports from Manage Data Visualization Configuration page. If a report has been configured incorrectly, the page may either display the wrong chart or display no chart.

1. From Home page enter Configure Metadata.

	[[/uploads/Configure_Metadata.png]]

2. Then enter Manage Data Visualization in CFL section.

	[[/uploads/Configure_Metadata_CFL_Section.png]]

3. Each tab corresponds to the chart that has been configured.

4. Each chart has:
	* Title in the middle of the page
	* The legend on the right, where you can filter the data
	* X and Y scale
	* Description, if provided
5. A bar chart:
	* Filter on the X scale, there is a selection for this with options at the top of the page
	* The sum of the data is displayed above each bar
6. The line chart has a table summarizing the data from the chart.

	[[/uploads/LIne_Chart_Matrix_Table.png]]

7. The chart should show data related to the selected filters, unless the selected filters are mutually exclusive (no data) then the graph shows all data as when first loaded.

8. The return button takes you to the previous page.

9. The download csv button allows you to download a csv file with the data that is mapped on the chart with active filters.

#### An example of data visualization in a line chart

[[/uploads/Line_Chart_Visualization.png]]

#### An example of data visualization in a bar chart

[[/uploads/Bar_Chart_Visualization.png]]