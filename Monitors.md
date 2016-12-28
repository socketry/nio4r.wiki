The `NIO::Monitor` class monitors a specific IO object and lets you introspect on why that object was selected. These methods are not thread safe unless you are holding the selector lock (i.e. if you're in a block passed to #select). Only use them if you aren't concerned with thread safety, or you're within a #select
block:

- ***#interests***: what this monitor is interested in (:r, :w, or :rw)
- ***#interests=***: change the current interests for a monitor (to :r, :w, or :rw)
- ***#readiness***: what I/O operations the monitored object is ready for
- ***#readable?***: was the IO readable last time it was selected?
- ***#writable?***: was the IO writable last time it was selected?

Monitors also support a ***#value*** and ***#value=*** method for storing a handle to an arbitrary object of your choice (e.g. a proc)