You configure the logger for your game in the `Logger_Configuration` script, which can be found, like most other configuration scripts, in the `_GAME_SETUP_` folder of the project template.

The script is very well documented, and its only a handful of settings you need to look at, to create the configuration, that is best for your game.

The default configuration is set in a way, that you have enough information in a crash log, have usable log-output in debug, release and beta configs, and chances are, that you don't want to change anything in your normal development cycles.

However, in every development project, there are points in time, where "something" does "something" wrong and you need a more detailled look. Then, this script will help you in receiving even raptor-internal logs, so you can see more clearly, what's going on.

But, let's start top-down with the configuration script:

## LOG_BUFFER_SIZE
This integer value is _the number of log lines_ to keep in an internal [[RingBuffer]]. Those lines will be written to the crash log. For a normal usecase, the last `200 lines` (which is default) should be more than enough. This is less a question of memory usage or performance (RingBuffer doesn't get faster or slower when you increase or decrease the line count), but more a help for you as the receiver of the crash log, because you don't want to study thousands of lines in the log of a crash report. It's the last few seconds before the game died, that matter.

But of course, you can set this to any value you see need for.

## LOG_FORMATTER
This is the formatter (appender) to be used when writing a log line. The default here is the `RaptorFrameFormatter`. See [[Log Formatters]] for a list of all available formatters and which output they produce.

