[comment]: # ({e88c898d-e88c898d})
# 1 Media types

[comment]: # ({/e88c898d-e88c898d})

[comment]: # ({dbad0c34-3c7a0fa2})
#### Overview

Media types are the delivery channels used for sending notifications and alerts from Zabbix.

Media types support the following delivery methods:

-   [Email](/manual/config/notifications/media/email)
-   [SMS](/manual/config/notifications/media/sms)
-   [Custom script](/manual/config/notifications/media/script)
-   [Webhook](/manual/config/notifications/media/webhook)

Media types are maintained in *Alerts* > *Media types*. Some media types come pre-defined in the default dataset. 
You just need to fine-tune their parameters to get them working.

![](../../../../assets/en/manual/config/notifications/media_type_list.png){width="600"}

To see how media types fit within the alerting process, let's look at the three requirements to deliver notifications from Zabbix to end users:

1. An action [operation](/manual/config/notifications/action/operation#configuring-an-operation) must be defined that sends notifications
2. A working [media type](#configuration) must be defined (such as *Email* that send alerts using SMTP)
3. User-level delivery details (such as e-mail addresses, phone numbers, etc) must be defined in [user media](#user-media)

[comment]: # ({/dbad0c34-3c7a0fa2})

[comment]: # ({6d474343-aab3354b})

###### Media type testing

To test if a configured media type works, click on *Test* in the media type list. 

The testing request will be sent to Zabbix server. Zabbix server will attempt to send an alert using the specified media type and will return the result to frontend. The frontend will wait for the server to return the results. Media type testing has a 65-second timeout by default (configurable in *Administration* > *General* > *[Timeouts](/manual/web_interface/frontend_sections/administration/general#timeouts)*).

See also testing details for:

- [Email](/manual/config/notifications/media/email#testing)
- [Webhook](/manual/config/notifications/media/webhook#testing)
- [Script](/manual/config/notifications/media/script#testing)

[comment]: # ({/6d474343-aab3354b})

[comment]: # ({8ccd9290-dfae5c19})

#### Configuration

To create a media type in Zabbix frontend:

-   Go to: *Alerts* > *Media types*
-   Click on *Create media type*
-   Enter parameters of the media type in the form

Some parameters are **common** for all delivery methods.

![](../../../../assets/en/manual/config/notifications/media_types_common.png){width="600"}

|Parameter|Description|
|--|--------|
|*Name*|Name of the media type.|
|*Type*|Select the delivery method for the media type.|
|*Description*|Enter a description for the media type.|
|*Enabled*|Mark the checkbox to enable the media type.|

For method-specific parameters, see [email](/manual/config/notifications/media/email#configuration), [SMS](/manual/config/notifications/media/sms#configuration), [custom alertscript](/manual/config/notifications/media/script#configuration), or [webhook](/manual/config/notifications/media/webhook#configuration) pages.

[comment]: # ({/8ccd9290-dfae5c19})

[comment]: # ({9ea08532-55a28037})

###### Message templates

The **Message templates** tab contains default messages per event type (problem, problem recovery, discovery, etc).

![](../../../../assets/en/manual/config/notifications/media_type_messages.png){width="600"}

Click on **Add** to define a default message (or **Edit** to update an existing message):

![](../../../../assets/en/manual/config/notifications/media/media_types2.png){width="600"}

|Parameter|Description|
|--|-----------|
|*Message type*|Type of an event for which the default message should be used.<br>Only one default message can be defined for each event type.<br>|
|*Subject*|Subject of the default message. The subject may contain macros. It is limited to 255 characters.<br>Subject is not available for SMS media type.|
|*Message*|The default message. It is limited to certain amount of characters depending on the database type (see [Sending messages](/manual/config/notifications/action/operation/message/) for more information).<br>The message may contain supported [macros](/manual/appendix/macros/supported_by_location).<br>In problem and problem update messages, expression macros are supported (for example, `{?avg(/host/key,1h)}`).|

Note that default messages are overridden by custom messages, if defined in [action
operations](/manual/config/notifications/action/operation#operation_details).

::: notewarning
Defining message templates is mandatory for all delivery methods, 
including webhooks or custom alert scripts that do not use default messages for notifications. 
For example, the action "Send message to Pushover webhook" will fail to send problem notifications, 
if the problem message for the Pushover webhook is not defined. 
:::

[comment]: # ({/9ea08532-55a28037})

[comment]: # ({22fbec32-161fb66e})

###### Options

The **Options** tab contains alert processing settings. 
The same set of options is configurable for each media type.

All media types are processed in parallel. 
While the maximum number of concurrent sessions is configurable per media type, 
the total number of alerter processes on the server can only be limited by the StartAlerters [parameter](/manual/appendix/config/zabbix_server). 
Alerts generated by one trigger are processed sequentially. 
So multiple notifications may be processed simultaneously only if they are generated by multiple triggers.

![](../../../../assets/en/manual/config/notifications/media/media_type_options.png){width="600"}

|Parameter|Description|
|--|--------|
|*Concurrent sessions*|Select the number of parallel alerter sessions for the media type:<br>**One** - one session<br>**Unlimited** - unlimited number of sessions<br>**Custom** - select a custom number of sessions<br>Unlimited/high values mean more parallel sessions and increased capacity for sending notifications. Unlimited/high values should be used in large environments where lots of notifications may need to be sent simultaneously.<br>If more notifications need to be sent than there are concurrent sessions, the remaining notifications will be queued; they will not be lost.|
|*Attempts*|Number of attempts for trying to send a notification. Up to 100 attempts can be specified; the default value is '3'. If '1' is specified, Zabbix will send the notification only once and will not retry if the sending fails.|
|*Attempt interval*|Frequency of trying to resend a notification in case the sending failed, in seconds (0-3600). If '0' is specified, Zabbix will retry immediately.<br>Time suffixes are supported, e.g., 5s, 3m, 1h.|

[comment]: # ({/22fbec32-161fb66e})

[comment]: # ({db1efc6e-cb94600e})
#### User media

While media types define **how** a notification will be sent, user media define **where** the notification must be sent.

User media (e.g. email address, webhook user ID, etc.) must be defined in the user profile regardless of the delivery method. An action sending messages to *Admin* user using webhook *X* will fail to deliver if the webhook *X* delivery details are not defined in the Admin user profile.

To define user media:

-   Go to *Users* > *Users* and open the user properties form (or go to *User settings* > *Notifications* of your own user profile)
-   Click on *Add* in the Media tab

![](../../../../assets/en/manual/config/notifications/media/user_media2.png){width="600"}

|Parameter|Description|
|--|--------|
|*Type*|The drop-down list contains the names of enabled media types.<br>Note that when editing a medium of a disabled media type, the type will be displayed in red.|
|*Send to*|Enter the contact information where messages should be sent.<br>For the email media type, multiple addresses can be added by clicking the ![](../../../../assets/en/manual/config/add_link.png) button below the address field. In this case, notifications will be sent to all listed addresses. For address examples, see the *Email* parameter description for the [email](/manual/config/notifications/media/email#configuration) media type.|
|*When active*|You can limit the time when messages are sent, for example, set the working days only (1-5,09:00-18:00). Note that this limit is based on the user [time zone](/manual/web_interface/time_zone). If the user time zone is changed and is different from the system time zone this limit may need to be adjusted accordingly so as not to miss important messages.<br>See the [Time period specification](/manual/appendix/time_period) page for description of the format.<br>User macros are supported.|
|*Use if severity*|Mark the checkboxes of trigger severities that you want to receive notifications for.<br>*Note* that the default severity ('Not classified') **must be** checked if you want to receive notifications for non-trigger [events](/manual/config/events).<br>After saving, the selected trigger severities will be displayed in the corresponding severity colors, while unselected ones will be grayed out.|
|*Status*|Status of the user media.<br>**Enabled** - is in use.<br>**Disabled** - is not being used.|

[comment]: # ({/db1efc6e-cb94600e})

[comment]: # ({7ba43dfc-54669df1})
#### Automated Gmail/Office365 media types

Gmail or Office365 users may benefit from easier media type configuration. 
The *Email provider* field in the mail media type configuration allows to select 
pre-configured options for Gmail and Office 365.

When selecting the Gmail/Office365 related options, it is only required to supply the sender email address/password to create a working media type. 

![](../../../../assets/en/manual/config/notifications/media_type_gmail.png){width="600"}

As soon as the email address/password is supplied, Zabbix will be able to automatically fill all required settings for Gmail/Office365 media types with the actual/recommended values, i.e., *SMTP server*, *SMTP server port*, *SMTP helo*, and *Connection security*. Because of this automation, these fields are not even shown, however, it is possible to see the SMTP server and email details in the media type list (see the *Details* column).

Note also that:

-   The password is not required for the relay options.
-   For Office365 relay, the domain name of the provided email address will be used to dynamically fill the SMTP server (i.e., replace "example.com" in `example-com.mail.protection.outlook.com` with the real value).

[comment]: # ({/7ba43dfc-54669df1})
