[comment]: # aside:1

[comment]: # ({b01f8696-e9ddc4ef})
# Image object

The following objects are directly related to the `image` API.

[comment]: # ({/b01f8696-e9ddc4ef})

[comment]: # ({40111e0a-eee50efa})
### Image

The image object has the following properties.

|Property|[Type](/manual/api/reference_commentary#data-types)|Description|
|--|--|------|
|imageid|ID|ID of the image.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *read-only*<br>- *required* for update operations|
|name|string|Name of the image.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* for create operations|
|imagetype|integer|Type of image.<br><br>Possible values:<br>1 - *(default)* icon;<br>2 - background image.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *constant*<br>- *required* for create operations|
|image|string|Base64 encoded image.<br>The maximum size of the encoded image is 1 MB. Maximum size can be adjusted by changing `ZBX_MAX_IMAGE_SIZE` constant value.<br>Supported image formats: PNG, JPEG, GIF, and WebP.<br><br>[Property behavior](/manual/api/reference_commentary#property-behavior):<br>- *required* for create operations|

[comment]: # ({/40111e0a-eee50efa})
