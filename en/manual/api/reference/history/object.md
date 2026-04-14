[comment]: # aside:1

[comment]: # ({4b78fc8f-57ba3541})
# History object

The following objects are directly related to the `history` API.

::: noteclassic
History objects differ depending on the item's type of information.
They are created by Zabbix server and cannot be modified via the API.
:::

[comment]: # ({/4b78fc8f-57ba3541})

[comment]: # ({70f843e0-399f1014})
### Float history

The float history object has the following properties.

|Property|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|clock|timestamp|Time when that value was received.|
|itemid|ID|ID of the related item.|
|ns|integer|Nanoseconds when the value was received.|
|value|float|Received value.|

[comment]: # ({/70f843e0-399f1014})

[comment]: # ({2c8fb2fa-3e505499})
### Integer history

The integer history object has the following properties.

|Property|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|clock|timestamp|Time when that value was received.|
|itemid|ID|ID of the related item.|
|ns|integer|Nanoseconds when the value was received.|
|value|integer|Received value.|

[comment]: # ({/2c8fb2fa-3e505499})

[comment]: # ({f2135f98-11561120})
### String history

The string history object has the following properties.

|Property|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|clock|timestamp|Time when that value was received.|
|itemid|ID|ID of the related item.|
|ns|integer|Nanoseconds when the value was received.|
|value|string|Received value.|

[comment]: # ({/f2135f98-11561120})

[comment]: # ({2a8d972e-8e4826ab})
### Text history

The text history object has the following properties.

|Property|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|id|ID|ID of the history entry.|
|clock|timestamp|Time when that value was received.|
|itemid|ID|ID of the related item.|
|ns|integer|Nanoseconds when the value was received.|
|value|text|Received value.|

[comment]: # ({/2a8d972e-8e4826ab})

[comment]: # ({ffd72938-0df964c4})
### Log history

The log history object has the following properties.

|Property|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|id|ID|ID of the history entry.|
|clock|timestamp|Time when that value was received.|
|itemid|ID|ID of the related item.|
|logeventid|integer|Windows event log entry ID.|
|ns|integer|Nanoseconds when the value was received.|
|severity|integer|Windows event log entry level.|
|source|string|Windows event log entry source.|
|timestamp|timestamp|Windows event log entry time.|
|value|text|Received value.|

[comment]: # ({/ffd72938-0df964c4})

[comment]: # ({7fb8891f-d2a097c1})
### Binary history

The binary history object has the following properties.

|Property|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|clock|timestamp|Time when that value was received.|
|itemid|ID|ID of the related item.|
|ns|integer|Nanoseconds when the value was received.|
|value|text|Received value.|

[comment]: # ({/7fb8891f-d2a097c1})
