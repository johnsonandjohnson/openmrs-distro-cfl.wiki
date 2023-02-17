# Charts

## Table of contents

* [Manage Data Visualization](#manage-data-visualization)
    * [Prerequisites](#prerequisites)
    * [Configuration](#configuration)
    * [Location-based chart data](#location-based-chart-data)
    * [An example of data visualization in a line chart](#an-example-of-data-visualization-in-a-line-chart)
    * [An example of data visualization in a bar chart](#an-example-of-data-visualization-in-a-bar-chart)

## Manage Data Visualization

The Manage Data Visualization page maps the configuration of your reports from Manage Data Visualization Configuration page. If a report has been configured incorrectly, the page may either display the wrong chart or display no chart.

### Prerequisites

* The Global Property **cflui.reportsForDataVisualizationConfiguration.uuid.list** must contains a JSON array of Report Definition UUIDs. Only Reports which are inlcuded in this property will be avaiable to configure as charts.

### Configuration

1. From Home page enter Configure Metadata.

	[[/uploads/Configure_Metadata.png]]

2. Then enter Manage Data Visualization in CFL section.

	[[/uploads/Configure_Metadata_CFL_Section-v2.png]]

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

### Location-based chart data

The source of chart's data is an OpenMRS report. It is possible to create seperate reports, and charts, for different locations, and using role-based limitations show the charts only to the specific users, but it might not be most convenient. 
The charts module provides a way to make a single chart with a single related report, that shows data depending on the user's login location.

To allow charts module to show only data from user's login location, the chart's report must have a location filter. 
The location filter must be named **locationIds** and must support a set of values.

The charts module ensures that the location filter is set with user's login location. 
For a user with System Developer role (usually only admin) all locations in the system are set, meaning System Developer will see all data.

#### Example configuration with SQL Data Set

1. The SQL Data Set must have locationIds parameter. Actually, at this step the name doesn't metter yet, but it's good to have it consistant. Some entities in OpenMRS reference Locations directly (like Visit), others indirectly (like Patient has a reference to PatientIdentifer which references Location), it's up to the author of the SQL Data Set to properly implement the filter. Below example shows SQL query with Patients filtered by their location, take note the SQL's IN operator is used.
[[/uploads/Chart_Visualization_locationbased_sqldataset.png]]

2. When creating Report Defintion, you need to create a parameter with exact name: locationIds.
[[/uploads/Chart_Visualization_locationbased_report.png]]

3. Also remember to properly map parameter from Report Definition to parameter in the Data Set.
[[/uploads/Chart_Visualization_locationbased_report_map.png]]

### An example of data visualization in a line chart

[[/uploads/Line_Chart_Visualization.png]]

### An example of data visualization in a bar chart

[[/uploads/Bar_Chart_Visualization.png]]