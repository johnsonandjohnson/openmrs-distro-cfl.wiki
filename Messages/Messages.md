### Manage messages

#### Patient

Manage Messages for patients provides an overview of the message schedule in the form of a table. The table depicts the patient and, if added, their caregivers. On this page, it is possible to edit the message schedules for patient and caregivers.

#### Caregiver

Manage Messages for caregivers provides an overview of the message schedule in the form of a table. The table depicts all the caregiver’s patients. On this page, it is only possible to edit a caregiver’s Best Contact Time. The caregiver’s message schedule for each patient can’t be edited on this page, because the message schedule for both patient and their caregiver(s) should be set and edited in the **patient’s Manage Messages** page.

#### Page content

[[/uploads/mes1.1.png]]

##### Best contact time

The user can set the best contact time for the patient or caregivers. A default best contact time is set by the application administrator. 

The purpose of best contact time functionality is to establish the exact time of delivering the scheduled messages.
If both call and SMS are scheduled for the same day, both should be received at the same time. If different message types are scheduled at the same time eg. an adherence report daily and a health tip, they will be played in the same call or send as text at the same time.

##### Time zone

The Time zone is depicted in a 24-hour format and is customizable for the application administrator. This best contact time is displayed below the header on the Calendar Overview page, Manage messages page, and Messages settings page.

The message schedule as well as the best contact time are always displayed in the Time zone set for the system by the application administrator. If you preview the data from the location using a different time zone than the one set for the system, the notification is presented in the Calendar Overview and Manage message pages. Exemplary notification:

[[/uploads/mes2.png]]

#### Edit messages

##### Page content

It is not possible to edit caregiver’s message schedule in caregiver’s Manage Messages. The messages for the caregiver regarding a particular patient should be edited in the patient’s Manage Messages screen.
The Edit Messages page contains information about each patient’s or caregiver's message schedule. Every message type needs to have its parameters set appropriately to initiate the process of delivering the message. If the fields like servicetype, frequency, start or end date, etc. are not filled, the message won’t be scheduled nor sent. The start date of messages setting is set to the patient’s registration day by default. The default values for the other parameters are set by the application administrator.

##### Setting available message types

The list of available message types is shown on the left pane. Every tab in this pane allows configuring the settings for the patient or caregiver. The application administrator can define default values for the settings of every message type.

##### Setting adherence report daily

The basic usage of this service is sending a reminder about taking pills and gathering info about the regularity of taking prescribed medication on a daily basis. The feedback is delivered either via an IVR call or SMS. Users can check on which days those messages are sent to the patient or caregiver.

The values to be defined are:

* Service type: IVR, SMS or deactivate the service. If the message is sent via IVR, the patient can report pill intake by pressing a number on the phone keypad. This is called adherence reporting and the responses are shown as a graph on the dashboard.
* Days to deliver the message: days can be checked or unchecked.
* Start of messages: the default setting is today.
* End of messages: the messages can stop after a fixed number of time or on a certain date or can have ‘no end date’.

If caregivers are enabled, the same settings need to be configured for each caregiver.

Parameters to set:

[[/uploads/mes3.png]]

##### Setting adherence report weekly

The basic usage of this service is sending a reminder of taking pills and gathering info of regularity of taking prescribed medication on a weekly basis. The feedback is delivered either via an IVR call or SMS. Users can check on which day of the week those messages are sent to the patient or caregivers.

The values to be defined are:

* Service type: IVR, SMS or deactivate the service. If the message is sent via IVR, the patient can report pill intake by pressing a number on the phone keypad. This is called adherence reporting and the responses are shown as a graph on the dashboard.
* Days to deliver the message: days can be checked or unchecked.
* Start of messages: the default setting is today.
* End of messages: the messages can stop after a fixed number of time or on a certain date or can have ‘no end date’.

The daily and weekly adherence reports are defined to allow the configuration of a schedule in which the patient/caregiver reports daily on the pill intake for the first month (service is ended after 28 times) and weekly reporting is defined as of month 2.

If caregivers are enabled, the same settings need to be configured for each caregiver.

Parameters to set:

[[/uploads/mes4.png]]

##### Setting adherence feedback

The basic usage of this service is to give feedback to patients/caregivers about the compliance of the patient with the medication schedule based on the adherence they have reported. A motivational message can be added to the feedback. For instance: the ‘Adherence Report Daily’ is activated for a patient. The patient receives a call every day and reports every time they have taken the medication. At the end of the week, the adherence feedback message will tell the patient, their adherence is 100% and they are doing fantastic.

Adherence feedback messages can be sent weekly or monthly. Messages scheduled on a monthly basis are scheduled for the first chosen weekday of the month.

The calculation of the adherence is done based on the patient/caregiver responses to the adherence report daily call and presented to the patient/caregiver with encouragement to continue taking their medicine correctly. The adherence in the current period (a week of the given month) can be compared to the previous period to provide feedback on whether the adherence is rising, falling or stable.

For adherence feedback three elements are calculated and presented in the message:

* Adherence level – the number of positive answers provided during a week presented in percentages.
* Adherence trend – a comparison of the adherence levels from the last period and the period before.
* Benchmark period – number of days for which the adherence level is calculated.

**Default calculation basis:**

* Adherence level:
	* 90% ≤ of positive answers - HIGH
	* 70%-90% of positive answers - MEDIUM
	* ≤ 70% of positive answers - LOW
* Adherence trend:
	* Over 5% less of positive answers in comparison to the previous time period – FALLING
	* Between 5% less and 5% more of positive answers in comparison to the previous time period – SAME
	* Over 5% more of positive answers in comparison to the previous time period – RISING

**Benchmark period:**
	* 7 days

All of the above calculation bases are customizable by the application administrator.

**Note:** Adherence feedback can sometimes vary between patients and their caregivers. It is because the results are calculated based on their own respective answers which may differ.

*Example:*

A new patient is registered and activated. Adherence report daily via call IVR is scheduled for every day of the week. The patient receives all of the scheduled messages for the whole week and gives positive answers for adherence report daily for seven days. With 100% positive answers the patient will get an adherence feedback message with a “high” adherence level and “same” adherence trend. Next week the patient receives all of the scheduled messages as well but gives one positive answer and six negative answers. The adherence level is now ~14% -that means that adherence feedback compared to the previous one should include “low” adherence level and “falling” adherence trend. 

Parameters to set:

[[/uploads/mes5.png]]

##### Setting health tips

Health tip messages empower patients or caregivers, motivate them while on treatment, and help to gain knowledge on a variety of topics like disease awareness, the importance of therapy compliance and healthy eating. This message type contains useful hints on health-related topics organized into categories. Each health tip provides a patient/caregiver with one piece of advice. Every patient/caregiver can receive a personalized set of health tips from selected categories.

The application user select the relevant categories from the dropdown list. A health tip is sent from every category alternatively. Health tips are only played once. When all health tips are played, the patient/caregiver will no longer receive these messages.

During an IVR call, it can be asked whether they liked the health tip that was played. The responses are stored in the database.

Available Health tips categories:

* Contact Tracing
* Caregiver
* Side Effect
* Treatment
* Prevention
* Spread

Parameters to set:

[[/uploads/mes6.png]]

##### Setting visit reminder

A patient/caregiver can receive a message whenever they have an upcoming visit scheduled in the medical facility. 

The message reminds the patient/caregiver about the date, the time and the location of the appointment.

By default, Visit Reminders are scheduled 7 days and 1 day before a planned visit. The Visit Reminder message uses data from the Visits module.

Parameters to set:

[[/uploads/mes7.png]]