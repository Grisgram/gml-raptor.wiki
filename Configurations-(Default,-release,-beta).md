A `raptor` project comes with four configurations, but for most cases, only three of them are relevant for you:

|Configuration|Used for|
|---|---|
|Default|Your default development configuration. `raptor's` _DEBUG MODE_ is active here. See [[Logger]] for more information about how you can configure the log output|
|release|Debug mode is off. File encryption is on. [[Logger]] configuration also applies here|
|beta|This is a _child_ configuration of `release`, meaning, all macro values of `release` are also available here. This configuration has been created to build an executable, that is _almost the same as a release_, but maybe you want to change some specific macros, like a server address or some bool flags, or a little different [[Logger]] configuration (to log more than errors-only)|
|unit_testing|Activating this will terminate the game immediately when started, but in the log you can see the results of all raptor unit tests.<br/>If you want to add your own unit tests to raptors unit testing engine, take a look in the `_unit_tests_` folder of raptor, the test engine is quite self-explanatory and it should be possible for you to easily add your own tests!|

