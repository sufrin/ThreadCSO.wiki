## Testing

## Debugger

Two aspects of this discussion

### The **external** interface

The **external** interface was implemented simply as a localhost website, with no possibility of
interacting with the running program.
This had the advantage that small code size and low complexity made it reliable and scrutable.
**But on the other hand** someone connecting to the website to postmortem a deadlocked or
livelocked program would get a single page containing backtraces for all the running processes as well as the states of all "registered" objects. This was acceptable for a _small_ system, and there was always enough information to find the cause of a deadlock.

But that the vthread technology could mean _thousands_ of running processes (and about the same number of channels) we have to do better than this. 

Ahsan has suggested offering more than just a single "dump everything" service at the debugger url.
This would be a nice idea if it didn't increase the complexity of the code that has to sit inside the running program. And it may still be feasible.

I propose we also investigate the implementation of a debugger protocol that can be offered on a different port to that of the debugger url, and that sends all the data structures of the debugger 
in response to a connection. At the other end of the connection would be smarter code that could  do a detailed analysis of the data and export _that_ analysis as a local website with more structure.
I think the analysis should include a test for "dependency cycles" between threads and channels that might explain deadlocks. 

### The **internal** interface

At the moment the internal interface (between running code and the debugger) is fairly nice. It's possible (see the debugger API) to annotate parts of the program with debugging hints that are accessible to the debugger "website" and can be (cheaply) elided at runtime. It's also 
possible to create likewise-accessible logs in the debugger. 

I worry about the size of the logs, though it might be straightforward to describe "triggers" that start and stop logging at various events on various channles.





## Network I/O

