### Throttles
Should be implemented per client.  An internal, library-wide, global throttle requires concurrency and timing handlers, which would introduce unnecessary overhead for clients with no need for a throttle.

### True Asynchronous Network Calls
There is no good reason for a client to perform queries or actions quickly enough to bludgeon the target Wiki.  If you must make queries or actions very quickly, then you are probably a server admin and should be instead using MediaWiki's built-in server-side scripts to accomplish your objective.