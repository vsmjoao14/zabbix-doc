[comment]: # ({e87d2514-c7c352d1})
# 5 Network maps

[comment]: # ({/e87d2514-c7c352d1})

[comment]: # ({330b8ea3-f69156a2})
#### Overview

Network map [export](/manual/xml_export_import) contains:

-   All related images
-   Map structure (all map settings, all contained elements with their settings, map links and map link status indicators)

::: notewarning
Any host groups, hosts, triggers, other maps or other elements that may be related to the exported map are not exported.
Thus, if at least one of the elements the map refers to is missing, importing it will fail.
:::

[comment]: # ({/330b8ea3-f69156a2})

[comment]: # ({c5b92c54-bc82aec8})
#### Exporting

To export network maps, do the following:

1. Go to *Monitoring* → *Maps*.
2. Mark the checkboxes of the network maps to export.
3. Click *Export* below the list.

![](../../../assets/en/manual/xml_export_import/export_maps.png)

Depending on the selected format, maps are exported to a local file with a default name:

-   `zabbix_export_maps.yaml` - in YAML export (default option for export);
-   `zabbix_export_maps.xml` - in XML export;
-   `zabbix_export_maps.json` - in JSON export.

[comment]: # ({/c5b92c54-bc82aec8})

[comment]: # ({937909ed-cc31311c})
#### Importing

To import network maps, do the following:

1. Go to *Monitoring* → *Maps*.
2. Click *Import* in the top right corner.
3. Select the import file.
4. Mark the required options in import rules.
5. Click *Import* in the bottom right corner of the configuration form.

![](../../../assets/en/manual/xml_export_import/import_maps.png){width="600"}

Import rules:

|Rule|Description|
|----|-----------|
|*Update existing*|Existing maps will be updated using data from the import file. Otherwise, they will not be updated.|
|*Create new*|New maps will be created using data from the import file. Otherwise, they will not be created.|

If you uncheck both map options and check the respective options for images, images only will be imported.
Image importing is only available to *Super admin* users.

A success or failure message of the import will be displayed in the frontend.

::: notewarning
If replacing an existing image, it will affect all maps that are using this image.
:::

[comment]: # ({/937909ed-cc31311c})

[comment]: # ({cf46e23d-53418cf1})
#### Export format

Export to YAML:

```yaml
zabbix_export:
  version: '7.0'
  images:
    - name: Zabbix_server_3D_(128)
      imagetype: '1'
      encodedImage: iVBOR...5CYII=
  maps:
    - name: 'Local network'
      width: '680'
      height: '200'
      label_type: '0'
      label_location: '0'
      highlight: '1'
      expandproblem: '1'
      markelements: '1'
      show_unack: '0'
      severity_min: '0'
      show_suppressed: '0'
      grid_size: '50'
      grid_show: '1'
      grid_align: '1'
      label_format: '0'
      label_type_host: '2'
      label_type_hostgroup: '2'
      label_type_trigger: '2'
      label_type_map: '2'
      label_type_image: '2'
      label_string_host: ''
      label_string_hostgroup: ''
      label_string_trigger: ''
      label_string_map: ''
      label_string_image: ''
      expand_macros: '1'
      background: {  }
      iconmap: {  }
      urls: {  }
      selements:
        - elementtype: '0'
          elements:
            - host: 'Zabbix server'
          label: |
            {HOST.NAME}
            {HOST.CONN}
          label_location: '0'
          x: '111'
          'y': '61'
          elementsubtype: '0'
          areatype: '0'
          width: '200'
          height: '200'
          viewtype: '0'
          use_iconmap: '0'
          selementid: '1'
          icon_off:
            name: Zabbix_server_3D_(128)
          icon_on: {  }
          icon_disabled: {  }
          icon_maintenance: {  }
          urls: {  }
          evaltype: '0'
      shapes:
        - type: '0'
          x: '0'
          'y': '0'
          width: '680'
          height: '15'
          text: '{MAP.NAME}'
          font: '9'
          font_size: '11'
          font_color: '000000'
          text_halign: '0'
          text_valign: '0'
          border_type: '0'
          border_width: '0'
          border_color: '000000'
          background_color: ''
          zindex: '0'
      lines: {  }
      links: {  }
```

[comment]: # ({/cf46e23d-53418cf1})

[comment]: # ({2e83c283-efe541b5})
### Exported elements

Exported elements are explained in the table below.

|Element|<|Type|Description|
|-|---|---|-----------------------|
|images|<| |Root element for images.|
|<|name|string|Unique image name.|
|^|imagetype|integer|Image type.<br>Possible values:<br>1 - Image;<br>2 - Background.|
|^|encodedImage|string|Base64 encoded image.|
|maps|<| |Root element for [maps](#maps).|

[comment]: # ({/2e83c283-efe541b5})

[comment]: # ({0250d445-9a766d06})
#### Maps

|Element|<|Type|Description|
|-|---|---|-----------------------|
|name|<|string|Unique map name.|
|width|<|integer|Map width, in pixels.|
|height|<|integer|Map height, in pixels.|
|label\_type|<|integer|Map element label type.<br>Possible values:<br>0 - Label;<br>1 - Host IP address;<br>2 - Element name;<br>3 - Status only;<br>4 - Nothing.|
|label\_location|<|integer|Map element label location by default.<br>Possible values:<br>0 - Bottom;<br>1 - Left;<br>2 - Right;<br>3 - Top.|
|highlight|<|integer|Enable icon highlighting for active triggers and host statuses.<br>Possible values:<br>0 - No;<br>1 - Yes.|
|expandproblem|<|integer|Display problem trigger for elements with a single problem.<br>Possible values:<br>0 - No;<br>1 - Yes.|
|markelements|<|integer|Highlight map elements that have recently changed their status.<br>Possible values:<br>0 - No;<br>1 - Yes.|
|show\_unack|<|integer|Problem display.<br>Possible values:<br>0 - Count of all problems;<br>1 - Count of unacknowledged problems;<br>2 - Count of acknowledged and unacknowledged problems separately.|
|severity\_min|<|integer|Minimum trigger severity to show on the map by default.<br>Possible values:<br>0 - Not classified;<br>1 - Information;<br>2 - Warning;<br>3 - Average;<br>4 - High;<br>5 - Disaster.|
|show\_suppressed|<|integer|Display problems, which would otherwise be suppressed (not shown) because of host maintenance.<br>Possible values:<br>0 - No;<br>1 - Yes.|
|grid\_size|<|integer|Cell size of a map grid in pixels.<br>Supported if `grid_show` is set to `0`.<br>Possible values: 20, 40, 50, 75 or 100.|
|grid\_show|<|integer|Display a grid in map configuration.<br>Possible values:<br>0 - Yes;<br>1 - No.|
|grid\_align|<|integer|Automatically align icons in map configuration.<br>Possible values:<br>0 - Yes;<br>1 - No.|
|label\_format|<|integer|Use advanced label configuration.<br>Possible values:<br>0 - No;<br>1 - Yes.|
|label\_type\_host|<|integer|Display label as host label.<br>Supported if `label_format` is set to `1`.<br>Possible values:<br>0 - Label;<br>1 - Host IP address;<br>2 - Element name;<br>3 - Status only;<br>4 - Nothing;<br>5 - Custom label.|
|label\_type\_hostgroup|<|integer|Display label as host group label.<br>Supported if `label_format` is set to `1`.<br>Possible values:<br>0 - Label;<br>2 - Element name;<br>3 - Status only;<br>4 - Nothing;<br>5 - Custom label.|
|label\_type\_trigger|<|integer|Display label as trigger label.<br>Supported if `label_format` is set to `1`.<br>Possible values:<br>0 - Label;<br>2 - Element name;<br>3 - Status only;<br>4 - Nothing;<br>5 - Custom label.|
|label\_type\_map|<|integer|Display label as map label.<br>Supported if `label_format` is set to `1`.<br>Possible values:<br>0 - Label;<br>2 - Element name;<br>3 - Status only;<br>4 - Nothing;<br>5 - Custom label.|
|label\_type\_image|<|integer|Display label as image label.<br>Supported if `label_format` is set to `1`.<br>Possible values:<br>0 - Label;<br>2 - Element name;<br>4 - Nothing;<br>5 - Custom label.|
|label\_string\_host|<|string|Custom label for host elements.<br>Supported if `label_type_host` is set to `5`.|
|label\_string\_hostgroup|<|string|Custom label for host group elements.<br>Supported if `label_type_hostgroup` is set to `5`.|
|label\_string\_trigger|<|string|Custom label for trigger elements.<br>Supported if `label_type_trigger` is set to `5`.|
|label\_string\_map|<|string|Custom label for map elements.<br>Supported if `label_type_map` is set to `5`.|
|label\_string\_image|<|string|Custom label for image elements.<br>Supported if `label_type_image` is set to `5`.|
|expand\_macros|<|integer|Expand macros in labels in map configuration.<br>Possible values:<br>0 - No;<br>1 - Yes.|
|background|<| |Root element for background image (if any).<br>Supported if `imagetype` is set to `2`.|
| |name|string|Background image name.|
|iconmap|<| |Root element for icon mapping (if any).|
| |name|string|Icon mapping name.|
|urls|<| |Root element for URLs used by maps or each map element.|
|<|name|string|Link name.|
|^|url|string|Link URL.|
|^|elementtype|integer|Map item type the link belongs to.<br>Possible values:<br>0 - Host;<br>1 - Map;<br>2 - Trigger;<br>3 - Host group;<br>4 - Image.|
|selements|<| |Root element for [map selements](#map-selements).|
|shapes|<| |Root element for map shapes.|
|<|type|integer|Shape type.<br>Possible values:<br>0 - Rectangle;<br>1 - Ellipse.|
|^|x|integer|X coordinates of the shape in pixels.|
|^|y|integer|Y coordinates of the shape in pixels.|
|^|width|integer|Shape width.|
|^|height|integer|Shape height.|
|^|text|string|Text inside of shape.|
|^|font|integer|Text font style.<br>Possible values:<br>0 - Georgia, serif;<br>1 - "Palatino Linotype", "Book Antiqua", Palatino, serif;<br>2 - "Times New Roman", Times, serif;<br>3 - Arial, Helvetica, sans-serif;<br>4 - "Arial Black", Gadget, sans-serif;<br>5 - "Comic Sans MS", cursive, sans-serif;<br>6 - Impact, Charcoal, sans-serif;<br>7 - "Lucida Sans Unicode", "Lucida Grande", sans-serif;<br>8 - Tahoma, Geneva, sans-serif;<br>9 - "Trebuchet MS", Helvetica, sans-serif;<br>10 - Verdana, Geneva, sans-serif;<br>11 - "Courier New", Courier, monospace;<br>12 - "Lucida Console", Monaco, monospace.|
|^|font\_size|integer|Font size in pixels.|
|^|font\_color|string|Font color represented in hexadecimal code.|
|^|text\_halign|integer|Horizontal alignment of text.<br>Possible values:<br>0 - Center;<br>1 - Left;<br>2 - Right.|
|^|text\_valign|integer|Vertical alignment of text.<br>Possible values:<br>0 - Middle;<br>1 - Top;<br>2 - Bottom.|
|^|border\_type|integer|Type of the border for the shape.<br>Possible values:<br>0 - None;<br>1 - Bold line;<br>2 - Dotted line;<br>3 - Dashed line.|
|^|border\_width|integer|Width of the border in pixels.|
|^|border\_color|string|Border color represented in hexadecimal code.|
|^|background\_color|string|Background (fill) color represented in hexadecimal code.|
|^|zindex|integer|Value for ordering all shapes and lines (z-index).|
|lines|<| |Root element for map lines.|
|<|x1|integer|X coordinates of the line point 1 in pixels.|
|^|y1|integer|Y coordinates of the line point 1 in pixels.|
|^|x2|integer|X coordinates of the line point 2 in pixels.|
|^|y2|integer|Y coordinates of the line point 2 in pixels.|
|^|line\_type|integer|Line type.<br>Possible values:<br>0 - None;<br>1 - Bold line;<br>2 - Dotted line;<br>3 - Dashed line.|
|^|line\_width|integer|Line width in pixels.|
|^|line\_color|string|Line color represented in hexadecimal code.|
|^|zindex|integer|Value for ordering all shapes and lines (z-index).|
|links|<| |Root element for links between map elements.|
|<|drawtype|integer|Link style.<br>Possible values:<br>0 - Line;<br>2 - Bold line;<br>3 - Dotted line;<br>4 - Dashed line.|
|^|color|string|Link color (6 symbols, hex).|
|^|label|string|Link label.|
|^|selementid1|id|ID of one element to connect.|
|^|selementid2|id|ID of the other element to connect.|
|linktriggers|<| |Root element for [link status indicators](#map-link-status-indicators).|

::: noteclassic
See also: [Map object](/manual/api/reference/map/object) (refer to the relevant property with a matching name).
:::

[comment]: # ({/0250d445-9a766d06})

[comment]: # ({9e64af52-40b8b222})
##### Map selements

|Element|<|Type|Description|
|-|---|---|-----------------------|
|elementtype|<|integer|Map element type.<br>Possible values:<br>0 - Host;<br>1 - Map;<br>2 - Trigger;<br>3 - Host group;<br>4 - Image.|
|elements|<| |Root element for Zabbix entities (host, host group, map, etc.) that are represented on the map.<br>All entities have their respective element (`host`, etc.; see, for example, [Export format](#export-format)).|
|label|<|string|Icon label.|
|label\_location|<|integer|Label location.<br>Possible values:<br>-1 - Use map default;<br>0 - Bottom;<br>1 - Left;<br>2 - Right;<br>3 - Top.|
|x|<|integer|Location on the X axis.|
|y|<|integer|Location on the Y axis.|
|elementsubtype|<|integer|Element subtype.<br>Supported if `elementtype` is set to `3`.<br>Possible values:<br>0 - Single host group;<br>1 - All host groups.|
|areatype|<|integer|Area size.<br>Supported if `elementtype` is set to `1`.<br>Possible values:<br>0 - Same as whole map;<br>1 - Custom size.|
|width|<|integer|Width of area.<br>Supported if `areatype` is set to `1`.|
|height|<|integer|Height of area.<br>Supported if `areatype` is set to `1`.|
|viewtype|<|integer|Area placement algorithm.<br>Supported if `elementsubtype` is set to `1`.<br>Possible values:<br>0 - Place evenly in the area.|
|use\_iconmap|<|integer|Use icon mapping for this element. Relevant only if icon mapping is activated on map level.<br>Possible values:<br>0 - No;<br>1 - Yes.|
|selementid|<|id|Unique element record ID.|
|icon\_off|<| |Root element for image to use when element is in 'OK' status.|
| |name|string|Unique image name.|
|icon\_on|<| |Root element for image to use when element is in 'Problem' status.|
| |name|string|Unique image name.|
|icon\_disabled|<| |Root element for image to use when element is disabled.|
| |name|string|Unique image name.|
|icon\_maintenance|<| |Root element for image to use when element is in maintenance.|
| |name|string|Unique image name.|
|urls|<| |Root element for URLs used by maps or each map element.|
|<|name|string|Link name.|
|^|url|string|Link URL.|
|evaltype|<|integer|Evaluation type for tags.|
|tags|<| |Root element for problem tags (for host and host group elements).<br>If tags are given, only problems with these tags will be displayed on the map.|
|<|tag|string|Tag name.|
|^|value|string|Tag value.|
|^|operator|integer|Operator.|

::: noteclassic
See also: [Map element object](/manual/api/reference/map/object#map-element) (refer to the relevant property with a matching name).
:::

[comment]: # ({/9e64af52-40b8b222})

[comment]: # ({0f0ec9b8-d0768fc5})
##### Map link status indicators

|Element|<|Type|Description|
|-|---|---|-----------------------|
|drawtype|<|integer|Link style when trigger is in the 'Problem' state.<br>Possible values:<br>0 - Line;<br>2 - Bold line;<br>3 - Dotted line;<br>4 - Dashed line.|
|color|<|string|Link color (6 symbols, hex) when trigger is in the 'Problem' state.|
|trigger|<| |Root element for trigger used to indicate link status.|
|<|description|string|Trigger name.|
|^|expression|string|Trigger expression.|
|^|recovery\_expression|string|Trigger recovery expression.|

::: noteclassic
See also: [Map link trigger object](/manual/api/reference/map/object#map-link-trigger) (refer to the relevant property with a matching name).
:::

[comment]: # ({/0f0ec9b8-d0768fc5})
