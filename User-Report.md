# Reports

## Table of contents

* [Navigation](#navigation)
    * [Homepage](#homepage)
    * [Report Overview Page](#report-overview-page)
    * [Report Page](#report-page)
        * [Queued or Running Section](#queuued-or-running)      
        * [Available for Download Section](#available-for-download)   
        * [Run report Section](#run-report)     
* [Roles and Privileges](#roles-and-privileges)


## Navigation

### Homepage

The reporting page can be found using the following path from the home page:
Home -> Report.

[[/uploads/UserReport_Nav1.png]]

### Overview Report page

In the Overview Report page you can find your reports. The headers and the order of the reports can be configured by the admin or if you have edit rights to the report application.

[[/uploads/UserReport_Nav2.png]]

To go to a report, click on one of the titles. This will bring you to the specific page of the report.

### Report page

In the Report page, you will find 3 sections:
1. Queued or Running
2. Run the report
3. Available for Download

[[/uploads/UserReport_Nav3.png]]

#### Queued or Running

In the Queued or Running section, you can find a list of all currently running reports, the start time, which parameters were used in that run and the status. This is mostly interesting for heavy reports so you can see how long they are running. Once the report is finished, the report will move to the "Available for Download" section.

[[/uploads/UserReport_Nav4.png]]

#### Run the report

In the "Run the report" section, you have multiple options depending on how the report administrator configured the report.
If the report has parameters (in the below example, the location parameter), they will show up first for you to select.
If the report has multiple output formats defined, the output format will become a dropbox and allows you to choose the format. If only one format is configured, you can not select it and it will be that output format by default.

[[/uploads/UserReport_Nav6.png]]

#### Available for Download

In the "Available for Download" section, you can find the finished reports. Here you can "Download" the report and get it in the format that was defined on run or "Preserve" the report for later so others and yourself can download the report at a later stage. If you don't preserve, the report will be lost after a day.

[[/uploads/UserReport_Nav5.png]]

## Roles and Privileges

For each report, you need to define which roles can access these reports. This is done by privilege levels that have to be part of your role. This configuration is done in the reportingUI.app definition and is usually done by the admin.

[[/uploads/UserReport_Nav7.png]]

Roles and Privileges can be created in the advanced administration page, where you can group certain privileges levels into one role and create privileges depending on the different reporting needs.

[[/uploads/UserReport_Nav8.png]]