# SMS

## Table of contents

* [Introduction](#introduction)
* [Description](#description)
* [Access rights](#access-rights)
* [Send SMS](#send-sms)
    * [Send a test SMS](#send-a-test-sms)
* [SMS settings](#sms-settings)
    * [SMS provider configuration](#sms-provider-configuration)
* [SMS events](#sms-events)
    * [SMS module API](#sms-module-api)
    * [API](#api)
* [SMS logs](#sms-logs)

## Introduction

The SMS Module was created to enable and track SMS sending for OpenMRS users.

It can be used to send SMS with configured content, time of sending and custom parameters to chosen recipients.

It enables to track all SMS messages sent including but not limited to their: 

* ID
* Phone Number
* Message Content
* SMS Direction
* Provider ID
* Delivery Status
* Error Message
* Modification Date
* Modified By
* OpenMRS ID

This module can be found [here](https://github.com/johnsonandjohnson/openmrs-module-sms).

## Description

The SMS API module provides implementers with an event-driven SMS framework. Implementers can test this module on its own to send SMS messages via the user interface. This module can also be combined with other modules to create event-based SMS messaging campaigns. This module connects with external SMS providers, like Nexmo. Providers are configured in the [SMS Settings](#sms-settings).

## Access rights

The SMS module protects access to its functionality using an SMS module privilege role in the OpenMRS Connect For Life™ application. Only the user with admin privileges has this role and can access the SMS functionalities by choosing "SMS"  from "System Administration".

[[/uploads/sms1.1.png]]

[[/uploads/sms1.2.png]]

## Send SMS

### Send a test SMS

In order to send a test SMS message using the OpenMRS user interface, follow the instructions below.

First, from the "SMS" panel, click the “Send” button.

[[/uploads/sms2.1.png]]

* Select which configuration you want to use – each configuration represent an SMS provider configured in the system.
* Select your delivery time from presented options – it is possible to set a delay.
* Enter the phone number(s) you want to use, separated by a comma. The format of the number (i.e. whether to include a leading zero) depends on the provider.
* Enter the message body to be sent. 
* Add custom parameters field to override or add lacking provider’s settings. It’s non-mandatory and admissible in a form key:value, for example: parameter:test.
* Click on the "Send" button.

[[/uploads/sms2.2.png]]

Following these steps should result in text messages being sent to the specified recipients. You can check the status of each message delivery in the SMS Logs.

**Note:** The message body field can be either a text message or a JSON containing a message template. Format of a message JSON template depends on the API of the SMS provider. Sending SMS with special characters might not work, it depends on the provider. More information available in [SMS Settings](#sms-settings).

## SMS Settings

### SMS provider configuration

In order to use the module to send text messages, you need to configure it to connect to an SMS provider.

To access this page, you need to click the “Settings” button on the "SMS" page.

[[/uploads/sms3.1.png]]

An SMS service provider is a business entity that provides SMS messaging services, but is not a mobile network operator. It acts as a middleman between mobile network operators and SMS service users. SMS service providers are also known as SMS gateway providers, SMS resellers or SMS brokers. This module was tested with Nexmo and Voxeo, however any SMS provider that exposes a REST API should be possible to integrate with this module.

While the module can be used with most SMS providers that support HTTP, a configuration template needs to be defined for a given provider. These templates define multiple technical aspects of configuration, such as interpreting response codes or mapping values to payload fields. 

Regardless of the selected provider, you can define a script to create an automatic response to messages sent to the Connect for Life™ instance. For more information see [Automatic Response Script](#automatic-response-script) section.

In order to use a particular provider, you need to define a configuration template for it.

The module however comes with templates predefined for several popular SMS providers, such as:
* Nexmo
* Voxeo
* Clickatell
* Nuntium
* IMI_Mobile
* Twilio
* KooKoo
* Plivo
* Vootoo
* Rancard

Depending on the SMS service you use, the required fields will differ and their values will differ. Make sure that the name of your configuration contains no spaces. The authorization credentials should be provided by the SMS service provider. If you are not sure what certain fields, please consult the documentation of your provider.

Remember to save the configuration before moving on.

[[/uploads/sms3.2.png]]

[[/uploads/sms3.3.png]]

You can also use this screen to import JSON files of configuration templates for additional providers. 

#### How to build a JSON configuration template

Templates are defined via JSON files including fields needed for desired provider settings. Example for Nexmo provider: 

    [
        {
            "name": "nexmo",
            "configurables": [
                "from",
                "api_key",
                "api_secret"
            ],
            "outgoing": {
                "maxSmsSize": "160",
                "maxRecipient": "1",
                "millisecondsBetweenMessages": "1",
                "exponentialBackOffRetries": "true",
                "hasAuthentication": "false",
                "request": {
                    "type": "POST",
                    "urlPath": "https://rest.nexmo.com/sms/json",
                    "recipientsSeparator": ",",
                    "bodyParameters": {
                          "api_key": "[api_key]",
                          "api_secret": "[api_secret]",
                          "from": "[from]",
                          "to": "[recipients]",
                          "text": "[message]"
                    }
                },
                "response": {
                    "multiLineRecipientResponse": "true",
                    "singleRecipientResponse": "true",
                    "extractSingleSuccessMessageId": "^ID: ([0-9a-zA-Z]+)$",
                    "extractSingleFailureMessage": "^ERR: (.*)$",
                    "extractSuccessMessageIdAndRecipient": "^ID: ([0-9a-zA-Z]+) To: ([0-9]+)$",
                    "extractFailureMessageAndRecipient": "^ERR: (.*) To: ([0-9]+)$"
                }
            },
            "status": {
                "messageIdKey": "apiMsgId",
                "statusKey": "status",
                "statusSuccess": "003|004|008",
                "statusFailure": "005|006|007|009|010|012|014"
            },
            "incoming": {
                "messageKey": "text",
                "senderKey": "from",
                "recipientKey": "to",
                "msgIdKey": "moMsgId",
                "timestampKey": "timestamp"
            }
        }
    ]
    
**name** – name of provider

**configurables** – section containing configurable fields (visible on UI):
* from – sender phone number 
* api_key – api key available from provider account
* api_secret – api secret available from provider account
* type – coding type

**outgoing** – section containing configuration fields for outgoing SMS:
* maxSmsSize – maximum size of one message
* maxRecipient – number of recipients for which one event is created
* millisecondsBetweenMessages – minimal number of milliseconds before sending next message to the provider
* exponentialBackOffRetries – flag determines if the module should back off exponentially between retries
* hasAuthentication – flag determines if the provider requires authentication

**request** – section containing config fields related to the request sending:
* type – type of HTTP request method
* urlPath – url to which the request is sent
* recipientsSeparator – separator used to separate recipients for the SMS
* millisecondsBetweenMessages - the number of milliseconds to wait between message requests

**bodyParameters** – section containing fields of request body:
* api_key - api key available from provider account
* api_secret - api secret available from provider account
* from – sender phone number
* to – recipient phone number
* text – content of message 
* type – coding type 

**response** – section containing fields related to the provider response:
* multiLineRecipientResponse – determines if recipients are provided in multiple lines
* singleRecipientResponse – determines if provider has a different type of response for single recipient
* extractSingleSuccessMessageId – the regex pattern that can be used for extracting ID from single success messages
* extractSingeFailureMessage - the regex pattern that can be used for extracting ID from single failure messages
* extractSuccessMessageIdAndRecipient – the regex pattern used for extracting the success message ID and its recipients 
* extractProviderStatus – the regex pattern used for extracting the raw provider status
* extractFailureMessageAndRecipient - the regex pattern used for extracting the success message and its recipients

**status** – section containing specific response statuses for provider:
* messageIdKey – the key of the ID of the message this status relates to
* statusKey – the key of the status
* StatusSuccess – the expected success status
* StatusFailure – the expected failure status

**incoming** – section containing config fields which provider uses to deal with incoming messages:
* messageKey – the key used by the provider to indicate the message
* senderKey – the key used by the provider to indicate the sender
* recipientKey – the key used by the provider to indicate the recipient
* msgIdKey – the key used by the provider to indicate the message ID 
* timestampKey – the key used by the provider to indicate the timestamp

#### Automatic Response Script

The Automatic Response Script is an optional function which allows advanced administrators or system integrators to define what response should be sent automatically to messages received by the system from the particular provider.
 
The Automatic Response Script is written in the [Velocity template language](https://velocity.apache.org/engine/2.3/user-guide.html#velocity-template-language-vtl-an-introduction).

The template execution must result in a valid JSON String representing an object with two properties. A mandatory `message` string with the test to sent and optional `customParameters` with an object which represents key-value pairs of custom parameters. The custom parameters are present during creation of outgoing request, see: [How to build a JSON configuration template](#how-to-build-a-json-configuration-template)

    {
        "message": String,
        "customParameters": {}
    }

The velocity context contains a reference with information about the message which caused the script to execute and references to configured Java services.

The `messageContext` reference is an object with following properties:
* config - the SMS configuration which has received the message, for details see: `org.openmrs.module.sms.api.configs.Config`
* senderPhoneNumber - a string with phone number of the message sender, as provided by the SMS provider (e.g.: it may not
 contain a plus prefix for a country code)
* message - a string with the message text
* receivedAt - a Java Date object of a date when the message was received
* providerMessageId - an ID of the message as provided by the SMS provider

Additionally, any service configured by the global parameter: `sms.velocity-template.context.beans.map`. The global parameter description has more details.

##### Simple Example

The example below shows the script with static response to any message from any sender.

    { "message": "Thank you for your message. If you have questions please contact your caregiver." }

[[/uploads/sms3.4.png]]

To any message received by the system, a following message will be sent:

    Thank you for your message. If you have questions please contact your caregiver.

##### Advanced example

The example below shows the script with different response text depending on whether the sender's phone number is registered in the system or not.
 
The global parameter `sms.velocity-template.context.beans.map` must be used to configure `cflPersonService` to be added to the Velocity context:

    cflPersonService:cflPersonService

The Automatic Response Script will render different JSON based on whether the phone number has been found or not:

    #set($normalizedSenderNumber = $messageContext.senderPhoneNumber)
    #set($persons = $cflPersonService.findByPhone($normalizedSenderNumber, false))
     
    #if($persons.size() > 0)
    { "message": "Thank you for your message. If you have questions please contact your caregiver." }
    #else
    { "message": "I'm sorry, we don't recognize your phone number." }
    #end

[[/uploads/sms3.5.png]]

## SMS Events

### SMS module API

The SMS module produces the following events through the SMS events module:
* Outbound SMS - Retrying
* Outbound SMS - Aborted
* Outbound SMS - Scheduled
* Outbound SMS - Pending
* Outbound SMS - Dispatched
* Outbound SMS - Delivery Confirmed
* Outbound SMS - Failure Confirmed
* Inbound SMS

These are the values of the event subject. The definition of these constants can be found in the following class. A separate module can use these to listen to events published by the SMS module.

### API

The SMS module provides a single service interface for raising "Send SMS" events in the system. The SMS API will split a single message into multiple messages based on a maximum character count of 160. Each split message will have its own send SMS event raised in the system.

In order to send the SMS the SmsService can be used. Interface for that service was placed below:

	public interface SmsService extends OpenmrsService {
	
		/**
			* This method allows sending outgoing sms messages through HTTP. The configuration specified in the {@link OutgoingSms}
			* object will be used for dealing with the provider.
			*
			* @param message the representation of the sms to send
			*/
		@Authorized(PrivilegeConstants.SMS_MODULE_PRIVILEGE)void send(final OutgoingSms message);
	}
	
The `send` method can be used to send the SMS based on provided configuration by `OutgoingSms` object.

In order to avoid adding a dependency to the SMS module, the event module can be used and we can prepare and fire the event (with `send_sms` subject) which will be subscribed by SendSmsEventListener (/api/src/main/java/org/openmrs/module/sms/api/event/SendSmsEventListener.java).

The SMS event structure expects the following properties:
* config - (optional) can be used to specify the name of the configuration, if missing the default configuration will be used (represented as `String`)
* recipients - one or more recipients (represented as `List<String>`)
* message - the content of the message to send (represented as `String`)
* delivery_time - if specified will schedule the message for future delivery using the OpenMRS scheduler (represented as `Date`)
* failure_count - (optional) internal failure counter (represented as `Integer`)
* openmrs_id - (optional) OpenMRS specific message GUID (represented as `String`)
* provider_message_id - (optional) provider specific message id (represented as `String`)
* custom_params - map of custom parameters (represented as `Map <String, String>`)

## SMS Logs

SMS Logs module enables tracking all SMS messages sent through the Connect For Life™ application.

To access, you need to click the “Logs” button on the "SMS" page:

[[/uploads/sms4.1.png]]

SMS Log can be searched by the recipient phone number or timestamp.

The table can be ordered by every column by clicking on the column header.

[[/uploads/sms4.2.png]]

[[/uploads/sms4.3.png]]

The SMS Logs table contains the following fields:
* ID – unique SMS identifier generated by the module
* Phone Number – recipient Phone Number (if a message has multiple recipients, a separate entry is created for each recipient)
* Message Content – SMS text 
* SMS Direction – Outbound or Inbound
* Timestamp – Date and Time of sending the message
* Provider ID – ID assigned to the message by the provider
* Provider Status – the status the provider assigned to this message
* Config – name of the configuration from SMS Settings used for sending this message
* Creation Date – date of sms sending request creation
* Delivery Status – delivery status of the SMS Message. This is a status predefined in the module. Provider statuses are mapped to these based on the configuration.
* Created By – database user that created the SMS record
* Error Message – error message displayed when error occurs during sending
* Modification Date – date of sms sending request modification (Note that SMS messages are modified when their status is updated by the provider)
* Modified By – user that was the last to change the SMS message
* OpenMRS ID – unique OpenMRS identifier of the SMS message