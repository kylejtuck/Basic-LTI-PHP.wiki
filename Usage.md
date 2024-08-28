## Manage tool consumers

Work in progress

Administrators should access the `<app_path>/admin/` (where `<app_path>` is the URL to the application) page to manage the platforms which are permitted to use the application. The page displays a list of defined tool platforms in name order.

### Adding/Editing LTI Apps (except LTI 1.3)

![admin](https://github.com/user-attachments/assets/c615f348-8086-43f1-90df-fd7269aefae5)

| Name | Description | Required? | Default Value |
|------|-------------|-----------|---------------|
| Name | A display name for this tool platform entry | Yes | None |
| Key | A unique string to identify the VLE connecting to the application | Yes | None |
| Secret | A secret used to secure the LTI launch | Yes | Random string |
| Enabled? | Whether launch requests from this platform should be accepted | No | No |
| Enable From | Date/time from which launch requests for this consumer key will be accepted (e.g. 1-Jul-2020 00:00) | No | None |
| Enable Until | Date/time until which launch requests for this consumer key will be accepted (e.g. 31-Jul-2020 23:59) | No | None |
| Protected? | Whether launch requests from this platform should only be accepted if the same GUID value is passed | No | No |
| Properties | Name and value pairs for the platform settings, such as those used to configure an [API hook](https://github.com/celtic-project/LTI-PHP/wiki/API-hooks) | No | None |
| Debug Mode? | Whether debug-level logging should be enabled for connections using this platform | No | No |

### Adding/Editing LTI 1.3 Apps
If LTI 1.3 is selected as the LTI version, the key and secret fields are hidden and replaced with the following:

![admin2](https://github.com/user-attachments/assets/98408d57-eb9b-4075-8b80-5c3fdab94a3e)

| Name | Description | Required? | Default Value |
|------|-------------|-----------|---------------|
| Platform ID | The platform's Platform ID | No | None |
| Client ID | The platform's Client ID | No | None |
| Deployment ID| The platform's Deployment ID | No | None |
| Authorization server ID | The platform's ID to use when making requests to its Authorization server | No | None |
| Authentication URL | The platform's Authentication request endpoint | No | None |
| Access token URL | The platform's Access Token service endpoint | No | None |
| Public key | The platform's public key in PEM format | No | None |
| JSON webkey URL (jku) | The platform's endpoint for retrieving its public keys | No | None |

These values should be provided by the platform. Note that:

1. A Platform ID, Client ID and a Deployment ID must all be specified
2. The Authorization server ID will default to the Access token URL is left blank
3. Only one or other of the JSON webkey URL and the public key is needed; it is not necessary to specify both (use whichever is provided by the platform)
4. A platform may be defined with both LTi 1.0/1.1/1.2 credentials and values for supporting LTI 1.3; the tool will then accept requests using any version of LTI

For a platform to be marked as available it must be both enabled and the current time must fall between any enable from/until dates specified. If a platform is not available, its row in the table will be displayed with a grey background. The version column is completed with data provided by an LTI launch request; the tool consumer GUID is displayed when placing the mouse over the value.

A new platform can be added by entering its details in the form provided at the bottom of the page. An existing platform definition can be edited by clicking on the edit icon in the Options column of the table. This will add its details in the table at the bottom of the page; click on the Update platform button to save any changes, or click on Cancel to clear the form. Click on the delete icon in the Options column to delete an existing platforms definition.

The launch URL (`<app_path>/connect.php`), consumer key and secret should be communicated by a secure means to the administrator of the VLE for which they were created so that they can be used to add the Rating application to their system.

## Dynamic Registration

The registration URL (`<app_path>/connect.php`) can be used in Moodle 3.10+ or Canvas to initiate a dynamic registration of the tool with the platform. This will automatically share the tool's LTI 1.3 details with the platform and add a platform definition to the tool. By default the new platform will not be enabled, but the following settings can be used to alter that:

| Name | Description | Example | Default Value |
|------|-------------|-----------|---------------|
| AUTO_ENABLE | When `true` newly registered platforms will be automatically enabled | true | false |

| ENABLE_FOR_DAYS | When the auto-enabling option is being used, this option can be used to set the number of days for which the platform will be enabled | 7 | NA |