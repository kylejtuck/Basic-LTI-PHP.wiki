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

