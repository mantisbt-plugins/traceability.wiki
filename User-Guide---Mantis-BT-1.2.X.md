# Installation
As for any Mantis BT plugin:
1. Download and unzip the plugin archive under <yourMantisRoot>/plugins folder
1. In MantisBT go to page Manage > Manage Plugins and click the **Install** link for the "Traceability" Plugin as shown below:
![Install link](https://github.com/mantisbt-plugins/traceability/blob/master/wiki/install_1_2_X.png)

# Configuration
Once installed, you can click the **Traceability** link to open the plugin configuration page as shown below:
![Traceability link](https://github.com/mantisbt-plugins/traceability/blob/master/wiki/config_link_1_2_X.png)

The plugin configuration page allows you to select:
* the status thresholds to warn about undefined requirement and undefined test in the analysis page of the plugin
* the custom fields for Requirement identifier and Test identifier
* the identifier delimiter to support identifier list in the selected custom fields
* the management threshold required to configure the status thresholds used in the analysis page of the plugin

## Custom fields selection
If no custom fields are configured in Mantis BT, the plugin configuration page displays by default the message "No string custom field found" as shown below:
![Default configuration view](https://github.com/mantisbt-plugins/traceability/blob/master/wiki/config_default_1_2_X.png)

To create new custom fields in Mantis BT, go to page Manage > Manage Custom Fields and click the **New Custom Field** button after indicating the name of this new custom field. Once clicked, a new configuration page is opened as shown below:
