## Testing

## Debugger

Two aspects to this discussion
* the **internal** interface
* the **external** interface

The **external** interface was implemented simply as a localhost website, with no possibility of
interacting with the running program.
This had the advantage that small code size and low complexity made it reliable and scrutable.
**But on the other hand** someone connecting to the website to postmortem a deadlocked or
livelocked program would get a single page containing backtraces for all the running processes as well as the states of all "registered" objects. This was acceptable for a _small_ system, and there was always enough information to find the cause of a deadlock.

But that the vthread technology could mean _thousands_ of running processes (and about the same number of channels) we have to do better than this. 

 

## Network I/O

