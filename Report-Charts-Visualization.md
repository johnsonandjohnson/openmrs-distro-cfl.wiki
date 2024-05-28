# Report Charts Visualization
This documentation provides an overview of the Report Charts Visualization for tracking Monthly Visit Compliance, Patients Adherence Per Month and Patients Cumulative. Below is the detailed description and usage instructions for all reports.

## Table of contents

* [Manage Data Visualization](#manage-data-visualization)
    * [Overview](#Overview)
    * [An example of data visualization in a line chart](#an-example-of-data-visualization-in-a-line-chart)
    * [An example of data visualization in a bar chart](#an-example-of-data-visualization-in-a-bar-chart)

## Manage Data Visualization

The Manage Data Visualization page maps the configuration of your reports from Manage Data Visualization Configuration page. If a report has been configured incorrectly, the page may either display the wrong chart or display no chart.

### Overview

1. From Home page enter Report Charts Visualization

![Screenshot(97)](https://github.com/johnsonandjohnson/openmrs-distro-cfl/assets/85225519/8f64b399-74e7-4a50-a2d7-2e569280ffbd)


2. The dashboard consists of three main tabs: (But it is possible to configure more) 

    **Monthly Visit Compliance** - Displays the number of visits per month categorized by visit status.

    **Patients Adherence Per Month (Values in %)** - Displays Patients adherence of calls during last month.

    **Patients Cumulative** - Displays Patients Cumulative.

![Screenshot(94)](https://github.com/johnsonandjohnson/openmrs-distro-cfl/assets/85225519/7f84e8ee-7542-4bf4-b741-006cde53db42)


3. Each chart has:
	* Title in the middle of the page
	* The legend on the right, where you can filter the data (By checking or unchecking one of the options)
	* **X-Axis** and **Y-Axis** scale
	* Description, if provided
4. A bar chart:
	* Filter on the X scale, there is a selection for this with options at the top of the page
	* The sum of the data is displayed above each bar

5. The chart shows data related to the selected filters, unless the selected filters are mutually exclusive (no data) then the graph shows all data as when first loaded.

6. The cancel button takes you to the previous page.

7. The download csv button allows you to download a csv file with the data that is mapped on the chart with active filters for further analysis.

### An example of data visualization in a line chart

![Screenshot(99)](https://github.com/johnsonandjohnson/openmrs-distro-cfl/assets/85225519/6d95c2a3-891d-4e0e-94d6-8028c9c6d48a)

### An example of data visualization in a bar chart (With "Scheduled" visits unchecked)

![Screenshot(98)](https://github.com/johnsonandjohnson/openmrs-distro-cfl/assets/85225519/65eb70c1-cb44-4da7-9063-6b457ae265a2)
