nio4r is a low-level library which is somewhat difficult to understand. This page will hopefully guide you through the basics of what to do when. This tutorial will assume we're using TCP but the basic principles can apply to any type of socket.

# Make a "Reactor" Loop

Nobody's forcing you to make an event loop, but that's generally how people use a nio4r-like API. We might start with something like this:

```ruby
selector = NIO::Selector.new

# Make some servers and/or new connections here
...

loop do
  # Wait for stuff to happen
  ...
end
```