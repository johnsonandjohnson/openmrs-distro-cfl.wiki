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
    * [Uuid of the report](#uuid-of-the-report)
    * [Create Global Properties](#create-global-properties)


## Navigation

### Homepage

The reporting page can be found using the following path from the home page:
Home -> Report.

[[/uploads/UserReport_Nav1.png]]

### Report Overview Page

In the Report Overview Page you can find your reports. The headers and the order of the reports van be configured by the admin or if you have edit rights to the report application

[[/uploads/UserReport_Nav2.png]]

To go to a report, click on one of the titles. This will bring you to the specific page of the report.

### Report Page

In the report page, you find 3 sections:
1. Queued or Running
2. Available for Download
3. Run the report

[[/uploads/UserReport_Nav3.png]]

#### Queuued or Running

In the Queued or Running section, you can find a list of all currently running reports, the start time, which parameters were used in that run and the status. This is mostly interesting for heavy reports so you can see how long they are running. Once the report is finished, the report will move to the available for download section.

[[/uploads/UserReport_Nav4.png]]

#### Available for download

In the Available for Download section, you can find the finished reports. Here you can download the report and get it in the format that was defined on run or preserve the report for later. Preserving you will save the report so other and yourself can download the report at a later stage. If you dont preserve, the report will be lost after a day.

[[/uploads/UserReport_Nav5.png]]

#### Run report

In the report section, you have multiple options depending on how the report administrator configured the report.
If the reports has parameters (in this example, the location parameter), they will show up as first for you to select.
If the report has multiple output formats defined, the output format will become a dropbox and allow you to choose the format. If only one format is configured, you can not select it and it will be that output by default

[[/uploads/UserReport_Nav6.png]]

## Roles and Privileges

For each report, you need to define which roles can access these reports. This is done by privilege levels that have to be part of your role. This configuration is done in the reportingUI.app definition and is usually done by the admin.

[[/uploads/UserReport_Nav7.png]]

Roles and Privileges can be created in the advanced administration page, where you can group certain privileges levels into one role and create privileges depending on the different reporting needs

[[/uploads/UserReport_Nav8.png]]

