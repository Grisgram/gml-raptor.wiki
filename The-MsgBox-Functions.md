There are two ways, to create a MessageBox:
* Using the `MessageBox` struct class with the constructor
* Using any of the predefined `msg_show_*` functions

# The MessageBox
This struct class creates a `MessageBoxWindow` and adds text and buttons to it.<br/>
All the `add_*` methods are chainable, so you can define your MessageBox in one go.

```JS
var msgbox = new MessageBox(MessageBoxWindow, "popup_instances", "=warnings/warning_title", "=warnings/server_not_found_retry_yn")
    .add_yes(function() {
        network_connect_to_server();
     })
    .add_no(function() {
        global._server_avail = false;
     })
   .show();
```
