# TLogging
This is Tender's personal logging engine.
## `function TLogging:info(msg, cfrom)`
This sends an info message to the console. By the way, messages are formatted like this: `[Tender.[logStatus] (today's date), Called from (wherever you called the function from)] (whatever you want to say)`
## `function TLogging:warn(msg, cfrom)`
This sends a warning message to the console.
## `function TLogging:error(msg, cfrom)`
This sends an error message to the console.
## `function TLogging:fatal(msg, cfrom)`
This sends a fatal error to the console, stopping your game.
## `function TLogging:assert(msg,val, cfrom)`
This sends a fatal error ONLY IF `val` isn't a true statement.