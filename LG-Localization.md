# Introduction

LG comes with a bunch of functions that shall make your life easier, when it comes to localized content.<br/>
In general, there are two types of functions: 

* Functions that start with `LG_` are end-user-functions and are here for you to be called.
* Functions that start with two underscores `__LG` are internal functions and should not be called directly.

In addition, LG offers some `#macro` definitions that shall help you create better readable code.<br/>
They follow the same scheme: Some start with `LG_` and are here for you to be used, some are internal and start with `__LG`.

# Macros
Most of the macros available for LG are configuration macros and have their docs directly in the `LG_Configuration` file. You can find this file in the `_GAME_SETUP_` section of the project template.<br/>

### Configuration macros
| Macro | Default | Description |
|---|---|---|
|`LG_DEFAULT_LANGUAGE`|`"en"`|Fallback language. Should contain 100% of all strings.|
|`LG_AUTO_INIT_ON_STARTUP`|`true`|If true, LG_Init() will be called for you.|
|`LG_ROOT_FOLDER`|`"locale/"`|Location of the locale files. An english and german default is included in the project template.|
|`LG_SCRIBBLE_COMPATIBLE`|`true`|If you use scribble too, leave this true.|

### Runtime macros
These macros hold valid values after the first run of `LG_Init()`.
| Macro | Description |
|---|---|
|`LG_AVAIL_LOCALES`|An array of two-letter-strings holding the available locales in this game.|
|`LG_OS_LANGUAGE`|The active locale of the underlying operating system.|
|`LG_CURRENT_LOCALE`|The currently active locale (= strings of this locale are currently loaded).|
