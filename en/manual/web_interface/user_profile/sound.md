[comment]: # ({0429da2a-0429da2a})
# 2 Sound in browsers

[comment]: # ({/0429da2a-0429da2a})

[comment]: # ({484fdf2f-ca9dfcae})
#### Overview

Sound is used in [global notifications](/manual/web_interface/user_profile/global_notifications).

For the sounds to be played in Zabbix frontend, *Frontend notifications* must be enabled in the user profile's *Frontend notifications* tab, with all trigger severities checked.
Additionally, sounds should be enabled in the global notification pop-up window.

If, for any reason, audio cannot be played on the device, the ![](../../../../assets/en/manual/config/mute_icon.png) button in the global notification pop-up window will remain permanently in the "mute" state, accompanied by the message "Cannot support notification audio for this device" upon hovering over the ![](../../../../assets/en/manual/config/mute_icon.png) button.

Sounds, including the default audio clips, are supported in MP3 format only.

The sounds of Zabbix frontend have been successfully tested in recent Firefox and Opera browsers on Linux, and in Chrome, Firefox, Microsoft Edge, and Opera browsers on Windows.

::: noteimportant
The autoplay of sounds might be disabled (by default) in recent browser versions.
In such cases, you need to enable this setting manually.
:::

[comment]: # ({/484fdf2f-ca9dfcae})
