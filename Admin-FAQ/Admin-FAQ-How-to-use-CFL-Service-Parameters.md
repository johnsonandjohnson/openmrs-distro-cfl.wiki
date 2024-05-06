# How to use CFL Service Parameters?

## Table of contents

* [Introduction](#introduction)
* [Two execution contexts](#two-execution-contexts)
* [Common parameters](#common-parameters)
* [Services](#services)
    * [Adherence report daily](#adherence-report-daily)
    * [Adherence report weekly](#adherence-report-weekly)
    * [Visit reminder](#visit-reminder)
    * [Health tip](#health-tip)
    * [Adherence feedback](#adherence-feedback)
* [How services should return these parameters](#how-services-should-return-these-parameters)

## Introduction

This manual describes parameters returned by existing CFL messaging services (adherence report daily, adherence report weekly, visit reminder, health tip and adherence feedback). These parameters comprise what we call a "**message execution**".

Message executions are, as the name suggests, scheduled executions for a message. The execution meaning delivery of the said message through the proper channel (SMS, call flow, etc.) at a given date.

The parameters listed in the manual are returned by these CFL services (they are returned by their underlying SQL definitions). These parameters control when and how the message will be executed and also are then made available to the channel, such as call flows.  

These parameters are saved in the database, so they can also be retrieved for past executions.

## Two execution contexts

In general, a CFL service can be executed in two contexts:
* Service scheduling
* The calendar UI

The first context is triggered by a periodically running scheduler. The job of the scheduler is to create service executions in the future. The service query will be executed for a future date range and will be expected to return execution for all messages that are to be delivered in that date range. 

The calendar context is different. This is triggered by the user viewing the message calendar on the GUI. The date range is determined by what the user is viewing, but it can be in the past, in the future or it can be a mix of both. When dealing with past executions, the service should retrieve them from the database, instead of creating the executions again. This is because some fields, such as status, can change for executions from the past – they might be for example, delivered or failed.

Services need to work in these two contexts and, whenever called, they should return appropriate executions for the date range. Each execution needs its parameters set.

## Common parameters

These parameters are shared between all of the services and control how and when  the message will be delivered:
* **EXECUTION_DATE** – when the message needs to be sent 
* **CHANNEL_ID** - call/sms/service deactivated, this will be used to select the channel used to send the message 
* **MESSAGE_ID** – id of the message, for now const 1
* **MESSAGE_STATUS** – status of the message, if it was not yet scheduled, it will be null

## Services

The standard CFL services also return their own custom properties, which are then used by the appropriate call flows tied to these services. These call flows will get these parameters when handling such an execution and may use them.

### Adherence report daily

This is a daily report sent with information about the adherence of a patient.
Returns no additional parameters, only common ones.

### Adherence report weekly

This is a weekly report sent with information about the adherence of a patient.
Returns no additional parameters, only common ones.

### Visit reminder

This is a reminder of an upcoming visit.

* **PATIENT_ID** – id of the patient for which this reminder is sent
* **ACTOR_ID** – id of the actor for which this reminder is sent, this usually will be the patient, but in some cases might be a related person, for example a caregiver
* **dateStarted** – start date of the visit for which this reminder is for
* **timeStarted** – start time of the visit for which this reminder is for
* **locationId** – id of the location at which the visit should take place (location is an OpenMRS entity)
* **visitTypeId** – database id of the visit type for this visit (visit type is an OpenMRS entity, it describes the type of the visit)

### Health tip

* **HEALTH_TIP_ID** - a comma separated list of health tip IDs for health tips that should be sent. Health tips are stored as concepts in OpenMRS, so this should match their concept ID. This list should not contain health tips that were played during the last call (see explanation below).

**Important:** The quantity of health tips which a patient should receive during one call should be configurable, so assume that there are three health tips per one call, so this service should return three health tips from a list of 15 that should be played during next call. In the next call, the next three health tips should be played, so the service should return next three tips of the remaining 12 health tips and so on. Order of returning health tips should be based on values from "*sort_weight*" column in the "*concept_set*" table.

### Adherence feedback

This is a feedback report about the patient’s adherence. In general, the idea is to tell them or their caregivers how well they are doing when it comes to adhering to their treatment.

* **ADHERENCE_LEVEL** – level of adherence of the patient, either *LOW*, *MEDIUM* or *HIGH*
* **ADHERENCE_TREND** – the trend of adherence, either *STABLE*, *RISING* or *FALLING*
* **ADHERENCE_LEVEL_CUT_OFF_SCORE_MEDIUM_LOW** – this is the value of the global OpenMRS property [messages.cutOffScoreForMediumLowAdherenceLevel](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#messagescutOffScoreForMediumLowAdherenceLevel)
* **ADHERENCE_LEVEL_CUT_OFF_SCORE_HIGH_MEDIUM** – this is the value of the global OpenMRS property [messages.cutOffScoreForHighMediumAdherenceLevel](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#messagescutOffScoreForHighMediumAdherenceLevel)
* **ADHERENCE_TREND_CUT_OFF_SCORE** – this is the value of the global OpenMRS property [messages.cutOffScoreForAdherenceTrend](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#messagescutOffScoreForAdherenceTrend), this controls how we determine whether adherence is rising or falling 
* **BENCHMARK_PERIOD** – this is the value of the global OpenMRS property [messages.benchmarkPeriod](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#messagesbenchmarkPeriod), means the period we look at to gauge adherence
* **NUMBER_OF_DAYS_USER_GAVE_YES_RESPONSE** – the number of days for which we got the *YES* response from the actor (meaning he adhered)
* **NUMBER_OF_DAYS_USER_GAVE_RESPONSE** - the number of days for which we got the *NO* response from the actor (meaning he didn't adhere)
* **ADHERENCE_LEVEL_BENCHMARK_PERIOD_AGO** – adherence level from a benchmark period ago
* **ADHERENCE_LEVEL_TWO_BENCHMARK_PERIODS_AGO** – adherence level from two benchmark periods ago

The cutoff values define the thresholds in % that have to be met for adherence level to be calculated as *LOW*, *MEDIUM* or *HIGH.* For example, the high_medium cutoff score can be defined as 90, and the medium_low as 70. In this case, everything above 90% adherence will be treated as *HIGH*, everything between 70% and 90% as *MEDIUM* and everything below 70% as *LOW*.

The **ADHERENCE_TREND_CUT_OFF_SCORE** variable controls how we determine adherence as rising or falling. If this value is set to 5, everything within 5% above or below of the previous period value will be treated as stable. If the adherence value is more than 5% lower than the adherence of the previous period, it will be treated as *FALLING*. Accordingly, if it is more than 5% higher than the previous period, it will be determined as *RISING*.

## How services should return these parameters

These parameters need to be returned by the top-level SELECT statement of its query. Here is an example from the Health Tip service (only the first lines are shown):

```sql
SELECT EXECUTION_DATE,
        MESSAGE_ID,
        CHANNEL_ID,
        NULL AS STATUS_ID,
        HEALTH_TIP_ID
    FROM (
    ...
```

After the service query is executed, these parameters will make up the service execution. If the service is called from a context of scheduling executions in the future, these executions will be scheduled for future execution. If this is from the context of displaying the executions on a calendar, this information will be used to show the executions on the calendar.
