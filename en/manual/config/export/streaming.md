[comment]: # (tags: connector)

[comment]: # ({cdb0d4ea-b45624e8})
# 2 Streaming to external systems

[comment]: # ({/cdb0d4ea-b45624e8})

[comment]: # ({bb58a629-c479d2fd})
#### Overview

It is possible to stream item values and events from Zabbix to external systems over HTTP (see [protocol details](#protocol)).

The tag filter can be used to stream subsets of item values or events.

Two Zabbix server processes are responsible for data streaming: `connector manager` and `connector worker`.
A Zabbix internal item `zabbix[connector_queue]` allows to monitor the count of values enqueued in the connector queue.

[comment]: # ({/bb58a629-c479d2fd})

[comment]: # ({c58b149e-cfad3c2f})
#### Configuration

The following steps are required to configure data streaming to an external system:

1\. Have a remote system set up for receiving data from Zabbix.
For this purpose, the following tools are available:

-   An example of a simple [receiver](https://git.zabbix.com/projects/ZT/repos/receiver/browse) that logs the received information in `events.ndjson` and `history.ndjson` files.
-   [Kafka connector for Zabbix server](https://git.zabbix.com/projects/ZT/repos/kafka-connector/browse) - a lightweight server written in Go, designed to forward item values and events from a Zabbix server to a Kafka broker.

2\. Set the required number of connector workers in Zabbix by adjusting the [`StartConnectors`](/manual/appendix/config/zabbix_server#startconnectors) parameter in `zabbix_server.conf`.
The number of connector workers should match (or exceed if concurrent sessions are more than 1) the configured connector count in Zabbix frontend.
Then, restart Zabbix server.

3\. Configure a new connector in Zabbix frontend (*Administration* > *General* > *Connectors*) and reload the server cache with the `zabbix_server -R config_cache_reload` command.

![](../../../../assets/en/manual/config/connector.png){width="600"}

Mandatory fields are marked by an asterisk.

|Parameter|Description|
|--|--------|
|*Name*|Enter the connector name.|
|*Data type*|Select the data type to stream:<br>**Item values** - stream item values from Zabbix to external systems;<br>**Events** - stream events from Zabbix to external systems.|
|*URL*|Enter the receiver URL. User macros are supported.|
|*Tag filter*|Export only item values or events matching the tag filter. If not set, then export everything.<br>It is possible to include as well as exclude specific tags and tag values. Several conditions can be set. Tag name matching is always case-sensitive.<br><br>There are several operators available for each condition:<br>**Exists** - include the specified tag names;<br>**Equals** - include the specified tag names and values (case-sensitive);<br>**Contains** - include the specified tag names where the tag values contain the entered string (substring match, case-insensitive);<br>**Does not exist** - exclude the specified tag names;<br>**Does not equal** - exclude the specified tag names and values (case-sensitive);<br>**Does not contain** - exclude the specified tag names where the tag values contain the entered string (substring match, case-insensitive).<br><br>There are two calculation types for conditions:<br>**And/Or** - all conditions must be met, conditions having the same tag name will be grouped by the Or condition;<br>**Or** - enough if one condition is met.|
|*Type of information*|Select the type of information (numeric (unsigned), numeric (float), character, etc.), by which to filter the item values that the connector should stream.<br>This field is available if *Data type* is set to "Item values".|
|*HTTP authentication*|Select the authentication option:<br>**None** - no authentication used;<br>**Basic** - basic authentication is used;<br>**NTLM** - NTLM ([Windows NT LAN Manager](http://en.wikipedia.org/wiki/NTLM)) authentication is used;<br>**Kerberos** - Kerberos authentication is used (see also: [Configuring Kerberos with Zabbix](/manual/appendix/items/kerberos));<br>**Digest** - Digest authentication is used;<br>**Bearer** - Bearer authentication is used.|
|*Username*|Enter the user name (up to 255 characters). User macros are supported.<br>This field is available if *HTTP authentication* is set to "Basic", "NTLM", "Kerberos", or "Digest".|
|*Password*|Enter the user password (up to 255 characters). User macros are supported.<br>This field is available if *HTTP authentication* is set to "Basic", "NTLM", "Kerberos", or "Digest".|
|*Bearer token*|Enter the Bearer token. User macros are supported.<br>This field is available and required if *HTTP authentication* is set to "Bearer".|
|*Advanced configuration*|Click the *Advanced configuration* label to display advanced configuration options (see below).|
|*Max records per message*|Specify the maximum number of values or events that can be streamed within one message.|
|*Concurrent sessions*|Select the number of sender processes to run for this connector. Up to 100 sessions can be specified; the default value is "1".|
|*Attempts*|Number of attempts for streaming data. Up to 5 attempts can be specified; the default value is "1".|
|*Attempt interval*|Specify how long the connector should wait after an unsuccessful attempt to stream data. Up to 10s can be specified; the default value is "5s".<br>This field is available if *Attempts* is set to "2" or more.<br>Unsuccessful attempts are those where establishing a connection has failed, or where the HTTP response code is not 200, 201, 202, 203, 204. Retries are **triggered** in case of communication errors or when the HTTP response code is not 200, 201, 202, 203, 204, 400, 401, 403, 404, 405, 415, 422. Redirects are followed, so 302 -> 200 is a positive response; whereas 302 -> 503 will trigger a retry.|
|*Timeout*|Specify the message timeout (1-60 seconds, default - 5 seconds).<br>Time suffixes are supported, e.g., 30s, 1m. User macros are supported.|
|*HTTP proxy*|You can specify an HTTP proxy to use in the following format:<br>`[protocol://][username[:password]@]proxy.example.com[:port]`<br>User macros are supported.<br><br>The optional `protocol://` prefix may be used to specify alternative proxy protocols (the protocol prefix support was added in cURL 7.21.7). With no protocol specified, the proxy will be treated as an HTTP proxy. By default, 1080 port will be used.<br><br>If *HTTP proxy* is specified, the proxy will overwrite proxy related environment variables like `http_proxy`, `HTTPS_PROXY`. If not specified, the proxy will not overwrite proxy-related environment variables. The entered value is passed on as is, no sanity checking takes place.<br>You may also enter a SOCKS proxy address. If you specify the wrong protocol, the connection will fail and the item will become unsupported.<br><br>Note that only simple authentication is supported with HTTP proxy.|
|*SSL verify peer*|Mark the checkbox to verify the SSL certificate of the web server.<br>The server certificate will be automatically taken from system-wide certificate authority (CA) location. You can override the location of CA files using Zabbix server or proxy configuration parameter [`SSLCALocation`](/manual/appendix/config/zabbix_server#sslcalocation).|
|*SSL verify host*|Mark the checkbox to verify that the *Common Name* field or the *Subject Alternate Name* field of the web server certificate matches.<br>This sets the [`CURLOPT_SSL_VERIFYHOST`](http://curl.haxx.se/libcurl/c/CURLOPT_SSL_VERIFYHOST.html) cURL option.|
|*SSL certificate file*|Name of the SSL certificate file used for client authentication. The certificate file must be in PEM^1^ format. User macros are supported.<br>If the certificate file also contains the private key, leave the *SSL key file* field empty. If the key is encrypted, specify the password in the *SSL key password* field. The directory containing this file is specified by Zabbix server or proxy configuration parameter [`SSLCertLocation`](/manual/appendix/config/zabbix_server#sslcertlocation).|
|*SSL key file*|Name of the SSL private key file used for client authentication. The private key file must be in PEM^1^ format. User macros are supported.<br>The directory containing this file is specified by Zabbix server or proxy configuration parameter [`SSLKeyLocation`](/manual/appendix/config/zabbix_server#sslkeylocation).|
|*SSL key password*|SSL private key file password. User macros are supported.|
|*Description*|Enter the connector description.|
|*Enabled*|Mark the checkbox to enable the connector.|

When the Kafka connector is configured with a comma-separated list of bootstrap broker addresses (for example `Kafka.URL=kafka1.example.com:9093,kafka2.example.com:9093`), the Kafka client connects to the broker(s) that respond first and uses their cluster metadata.
If the list contains addresses from different Kafka clusters, only the fastest-responding cluster will be used and other addresses will be logged as unavailable; as a result, startup warnings such as the following may appear even though the connector is connected:

```default
kafka cluster connected, but broker(s) "kafka1.example.com:9093, kafka2.example.com:9093" unavailable; will retry on message send if active brokers fail 
```

In some environments (private networks, container networks or non-standard DNS/hosts setups) hostnames or IPs may resolve to loopback addresses (for example `127.0.0.1`/`localhost`) or be normalized by the client, which can make such warnings misleading.
To reduce confusion, ensure all `Kafka.URL` addresses belong to the same Kafka cluster, verify DNS resolution from the connector host and the brokers' `advertised.listeners`, and prefer addresses that resolve to the broker's advertised address.

[comment]: # ({/c58b149e-cfad3c2f})

[comment]: # ({3208b284-b67df609})
#### Protocol

Communication between the server and the receiver is done over HTTP using REST API, NDJSON, "Content-Type: application/x-ndjson".

For more details, see [Newline-delimited JSON export protocol](/manual/appendix/protocols/real_time_export).

[comment]: # ({/3208b284-b67df609})

[comment]: # ({fd0d393d-ae5d9204})
##### Server request

Example of streaming item values:

```json
POST /v1/history HTTP/1.1
Host: localhost:8080
Accept: */*
Accept-Encoding: deflate, gzip, br, zstd
Content-Length: 628
Content-Type: application/x-ndjson
 
{"host":{"host":"Zabbix server","name":"Zabbix server"},"groups":["Zabbix servers"],"item_tags":[{"tag":"foo","value":"test"}],"itemid":44457,"name":"foo","clock":1673454303,"ns":800155804,"value":0,"type":3}
{"host":{"host":"Zabbix server","name":"Zabbix server"},"groups":["Zabbix servers"],"item_tags":[{"tag":"foo","value":"test"}],"itemid":44457,"name":"foo","clock":1673454303,"ns":832290669,"value":1,"type":3}
{"host":{"host":"Zabbix server","name":"Zabbix server"},"groups":["Zabbix servers"],"item_tags":[{"tag":"bar","value":"test"}],"itemid":44458,"name":"bar","clock":1673454303,"ns":867770366,"value":123,"type":3}
```

Example of streaming events:

```json
POST /v1/events HTTP/1.1
Host: localhost:8080
Accept: */*
Accept-Encoding: deflate, gzip, br, zstd
Content-Length: 333
Content-Type: application/x-ndjson
 
{"clock":1673454303,"ns":800155804,"value":1,"eventid":5,"name":"trigger for foo being 0","severity":0,"hosts":[{"host":"Zabbix server","name":"Zabbix server"}],"groups":["Zabbix servers"],"tags":[{"tag":"foo_trig","value":"test"},{"tag":"foo","value":"test"}]}
{"clock":1673454303,"ns":832290669,"value":0,"eventid":6,"p_eventid":5}
```

[comment]: # ({/fd0d393d-ae5d9204})

[comment]: # ({9721b59d-89101d44})
##### Receiver response

The response consists of the HTTP response status code and the JSON payload.
The HTTP response status code must be "200", "201", "202", "203", or "204" for requests that were handled successfully, other for failed requests.

Example of success:

```json
localhost:8080/v1/history": HTTP/1.1 200 OK
Date: Wed, 11 Jan 2023 16:40:30 GMT
Content-Length: 0
```

Example with errors:

```json
localhost:8080/v1/history": HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json
Date: Wed, 11 Jan 2023 17:07:36 GMT
Content-Length: 55
 
{"error":"invalid character '{' after top-level value"}
```

[comment]: # ({/9721b59d-89101d44})
