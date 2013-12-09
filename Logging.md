Logging, like all of the topics discussed, is a large discussion. To begin with, one can legitimately ask why one has to log anything at all? Logging can be used to your advantage in many ways. In the previous section we discussed error handling. When a program encounters a problem that prevents further execution it will stop with an error. It is common sense to capture that error message in order to investigate the source after the fact. Another prominent use case, especially in the context of data analysis, is the use of logs to collect, transport and even store data. Good code needs a careful consideration of how to use logging.

### In general

Each log message has an associated log level. 

Level | Meaning
--- | ---
DEBUG | Very verbose - useful when developing a program
INFO | Confirms that something is working as expected
WARNING | Program is still running, but something unexpected happened or might soon happen
ERROR | A problem has caused a failure in the code execution
CRITICAL | The program has crashed completely

When specifying log messages in your code, you should think about what level to set for the message. This will become less abstract in the examples below.

### Python



### R

