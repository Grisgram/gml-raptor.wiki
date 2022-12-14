`raptor` also uses the broadcasting system internally, all its messages are prefixed with `__raptor_<message_name>` to avoid collisions with your own custom messages.

However, it might be handy to listen to some of the `raptor`-internal messages, as some of them can be of interest for your running game.<br/>

Here is a list of the internal messages sent by `raptor`.
|Name|Sent when|Data|
|--|--|--|
|Name `__raptor_msgbox_opened`<br/>or macro<br/>`__RAPTOR_BROADCAST_MSGBOX_OPENED`|When a MessageBox instance gets shown in the screen (Whenever any of the `msg_show_*` functions is called or a `MessageBox` instance is created and the `show` function is called)|- no data attached -|
|Name `__raptor_msgbox_closed`<br/>or macro<br/>`__RAPTOR_BROADCAST_MSGBOX_CLOSED`|When a MessageBox instance is closed|- no data attached -|
|Name `__raptor_popup_shown`<br/>or macro<br/>`__RAPTOR_BROADCAST_POPUP_SHOWN`|When the `show_popup` function of `raptor` gets called|Holds the name of the layer group that has been made visible<br/>`{ layer_group_name: "layer_wildcard" }`|
|Name `__raptor_popup_hidden`<br/>or macro<br/>`__RAPTOR_BROADCAST_POPUP_HIDDEN`|When the `show_popup` function of `raptor` gets called|Holds the name of the layer group that has been made invisible<br/>`{ layer_group_name: "layer_wildcard" }`|

