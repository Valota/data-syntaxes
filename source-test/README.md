# data-syntax-source-test

Data syntax of [source-test](https://github.com/Valota/source-test), the source for testing the
Valotalive source chain end to end, read by the display app
[app-source-test](https://github.com/Valota/app-source-test).

`data` is the wall syntax's list of posts, unchanged. `logRequests` lists log messages the tester
has asked for on the source's control page: the app sends each of them with `logToServer()` from
every display it runs on, which tests the path display → log server → Slack end to end.
