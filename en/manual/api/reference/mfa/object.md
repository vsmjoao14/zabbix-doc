[comment]: # aside:1

[comment]: # ({55e035dc-c8ce81a4})
# MFA object

The following objects are directly related to the `mfa` API.

[comment]: # ({/55e035dc-c8ce81a4})

[comment]: # ({264055a6-fcc631a5})
### MFA

The MFA (Multi-Factor Authentication) object has the following properties.

|Property|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|mfaid|ID|ID of the MFA method.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *read-only*<br>- *required* for update operations|
|type|integer|Type of the MFA method.<br><br>Possible values:<br>1 - TOTP (Time-based One-Time Passwords);<br>2 - Duo Universal Prompt.|
|name|string|Unique name of the MFA method.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* for create operations|
|hash\_function|integer|Type of the hash function for generating TOTP codes.<br><br>Possible values:<br>1 - SHA-1;<br>2 - SHA-256;<br>3 - SHA-512.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* if `type` is set to "TOTP"|
|code\_length|integer|Verification code length.<br><br>Possible values:<br>6 - 6-digit long;<br>8 - 8-digit long.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* if `type` is set to "TOTP"|
|api\_hostname|string|API hostname provided by the Duo authentication service.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* if `type` is set to "Duo Universal Prompt"|
|clientid|string|Client ID provided by the Duo authentication service.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* if `type` is set to "Duo Universal Prompt"|
|client\_secret|string|Client secret provided by the Duo authentication service.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *write-only*<br>- *required* if `type` is set to "Duo Universal Prompt"|

[comment]: # ({/264055a6-fcc631a5})
