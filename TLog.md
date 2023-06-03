# TLog
This is Tender's personal logging engine.
## `function TLogging:info(msg, cfrom)`
This sends an informational message to the console. By the way, messages look like: `[Tender.[logStatus] (today's date), Called from (wherever you called the function from)] (whatever you want to say)`
## `function TLogging:warn(msg, cfrom)`
This sends a message to the console to give a warning.
## `function TLogging:error(msg, cfrom)`
This sends an error message to the console.
## `function TLogging:fatal(msg, cfrom)`
This sends a fatal error to the console, stopping your program.
## `function TLogging:assert(msg,val, cfrom)`
This only sends a fatal error and stops the program ONLY IF `val` isn't a true statement. For example, if you passed in `1 == 0` to the `val` variable, it would stop your program. But that wouldn't happen if you passed in `1 == 1` instead.