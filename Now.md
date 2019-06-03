### `Now`
Allows indirection for using the current time. Frequently (for example, during testing) one will want to have code operate as if 'now' was a different time that the actual time the code was being run. Code can be designed to take time values as parameters, but there will still be times at which one will want use the value returned by `DateTime.Now`. By instead using `Now.DateTime`, users can control the value seen by their code.

There are two modes:
1. Offset - Specify an offset amount of time relative to the value of `DateTime.Now`. For example, in a different time-zone.
2. Absolute - Specify the exact time. For example, in a test script.