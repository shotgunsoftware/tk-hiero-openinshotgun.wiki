This app adds a context menu to the Hiero spreadsheet and timeline that allows you to 
open a given track item in Shotgun if there is a Shot for that item.

<center>
<img src='images/open_in_shotgun.png' class='drop-shadow'>
</center>

You typically configure this app by adding it to the time line and spreadsheet menus in 
Hiero by adding the following to the Shotgun Engine for Nuke configuration:

```yaml
    timeline_context_menu:
    - {app_instance: tk-hiero-openinshotgun, keep_in_menu: false, name: "Open in Shotgun", requires_selection: true}
    spreadsheet_context_menu:
    - {app_instance: tk-hiero-openinshotgun, keep_in_menu: false, name: "Open in Shotgun", requires_selection: true}
```


