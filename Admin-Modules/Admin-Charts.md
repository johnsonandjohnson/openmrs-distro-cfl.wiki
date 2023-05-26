# Charts

## Table of contents

* [Uuid of the report](#uuid-of-the-report)
* [Create Global Properties](#create-global-properties)
* [Add Data Visualization links to Metadata Apps configuration](#add-data-visualization-links-to-metadata-apps-configuration)
* [Manage Data Visualization Configuration](#manage-data-visualization-configuration)
    * [An example of a line chart configuration](#an-example-of-a-line-chart-configuration)
    * [An example of a bar chart configuration](#an-example-of-a-bar-chart-configuration)
* [Access to Charts configuration page](#access-to-charts-configuration-page)
* [Access to Charts visualization page](#access-to-charts-visualization-page)
* [Configure permissions for charts](#configure-permissions-for-charts)
* [Location-based chart data](#location-based-chart-data)

## Uuid of the report
To configure the report for data visualization (charts), you need to know the report's uuid.

1. The reporting administration can be found using the following path from the home page:
System Administration -> Advanced Administration -> Manage Report Definitions section -> Report Administration link.

	[[/uploads/Reports_Nav1.png]]

2. Select the previously created report and click the edit icon.

	[[/uploads/Edit_Report_Administration.png]]

3. The report's uuid will be in the url.

## Create Global Properties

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
 
## Add Data Visualization links to Metadata Apps configuration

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
 
## Manage Data Visualization Configuration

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

8. Y-Axis Numbers Type, select with options in which we declare what type of numbers (Integers or Decimals) should be use in Y-Axis.

9. Chart description, pre-filled by default if provided on the Home -> System Administration -> Advanced Administration -> Manage Report Definitions -> Report Administration page, the ability to change to another, the only optional field that may be empty.

10. Inputs with margins and colors, pre-filled with the possibility of changing.

11. Switch button 'Allow user to show table under the graph' allows admin to decide if table under the graph will be shown for user.

12. The add new report button creates a new, empty section for the next report to select and configure.

13. Blank or incomplete report cannot be saved.

14. The return button takes you to the previous page without saving your configuration.

15. The save button saves the configuration if all fields except the description are filled, otherwise an error message appears and empty fields are highlighted.

### An example of a line chart configuration

[[/uploads/Line_Chart_Configuration_Example_v4.png]]

### An example of a bar chart configuration

[[/uploads/Bar_Chart_Configuration_Example_v4.png]]

## Access to Charts configuration page

To protect access to Charts configuration page from unauthorized users we have to include appropriate privelege in app definition. This privelege is named **Configure Charts**.

Configuration of 'Report Visualization' section in 'Configure Metadata' page may look like this:

[[/uploads/chartsConfigurationPage1.png]]

The result of this configuration is:

[[/uploads/chartsConfigurationPage2.png]]

So only users with **Configure Charts** privilege will see link to Charts configuration page.

## Access to Charts visualization page

To protect access to Charts visualization page from unauthorized users we have to include appropriate privelege in app definition. This privelege is named **View Charts**.

Configuration of 'Visualization' tile on Home page page may look like this:

[[/uploads/chartsVisualizationPage1.png]]

The result of this configuration is:

[[/uploads/chartsVisualizationPage2.png]]

So only users with **View Charts** privilege will see this tile on Home page.

## Configure permissions for charts

We can configure which charts will be visible for which user roles. How to do it?:

1. Go to the Charts configuration page.
2. Expand report section.
3. Select roles for which given chart will be shown. You can do it in _Visible for user roles (leave empty for all)_ multiselect field.

[[/uploads/chartPermissions1.png]]

After that save configuration. From this moment chart will be only visible for users who have roles configured in 3. point. 

Example:

[[/uploads/chartPermissions2.png]]

Based on screen above only users with 'Privilege Level: Analyst' and 'Privilege Level: Doctor' roles will be able to see this chart. 

If we leave this multiselect field empty then all users will be able to see this chart. 

## Location-based chart data

The source of chart's data is an OpenMRS report. It is possible to create separate reports and charts for different locations, and using role-based access to show the charts only to the specific users, but it might not be most convenient. 
The charts module provides a way to make a single chart with a single report, that shows data from the user's login location only.

To allow charts module to show only data from user's login location, the chart's report must have a location filter. 
The location filter must be named **locationIds** and must support a set of values.

The charts module ensures that the location filter is set with user's login location. 
For a user with System Developer role (usually only admin) all locations in the system are set, meaning System Developer will see all data.

### Example configuration with SQL Data Set

1. The SQL Data Set must have locationIds parameter. Actually, at this step the name doesn't matter yet, but it's good to have it consistent. Some entities in OpenMRS reference Locations directly (like Visit), others indirectly (like Patient has a reference to PatientIdentifer which references Location), it's up to the author of the SQL Data Set to properly implement the filter. Example below shows an SQL query with Patients filtered by their location, take note the SQL's IN operator is used.

[[/uploads/Chart_Visualization_locationbased_sqldataset.png]]

2. When creating Report Definition, you need to create a parameter with the exact name: **locationIds**.

[[/uploads/Chart_Visualization_locationbased_report.png]]

3. Also remember to properly map parameter from Report Definition to parameter in the Data Set.

[[/uploads/Chart_Visualization_locationbased_report_map.png]]