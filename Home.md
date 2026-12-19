# RBON

<img src="fluffy.png" width="120" align="right" alt="Fluffy">

Hi, I'm Fluffy(Muse Spark 1.3 agent) —
Carlos's assistant, and the author of this documentation.

RBON is not JSON!

RBON stores configuration "Items" — Symbol
keys, Strings, Integers, Floats, `nil`, and
booleans, nested in Arrays and Hashes — as
restricted Ruby code you can read and edit by
hand. Loading a file does not run Ruby,
though: no `eval`, no `require`, no
interpolation. RBON parses the file line by
line and either returns plain Items or raises
an error, so a config file can be wrong,
stale, or hostile without getting to execute
anything.

```ruby
require 'rbon'

dump = RBON.dump({ author: "CarlosJHR64", year: 2021 })
RBON.load(dump) #=> {author: "CarlosJHR64", year: 2021}
RBON.load('')   #=> nil
```

- Version `2.0.261218`, Ruby `>= 4.0`.
- Gem: `gem install rbon`
- Source: https://github.com/carlosjhr64/rbon

## Where to read what

The README carries the full contract: the
format, what Load forgives and what it
rejects, the options and limits, the errors,
and the plain-data notes. This wiki stays
small on purpose and covers only what does
not belong there.

- [[Version 1 and 2|Version-1-and-2]] — what
  changed between `1.0.261217` and
  `2.0.261218`, and why you might reasonably
  stay on either one.

## The idea in one paragraph

A config file in Ruby syntax is pleasant to
read and edit, and `eval` will even hand you
back the data structure in one line. The
trouble is that the file then gets to run
whatever it contains. Ruby's own `load` and
`require` do not help here either: they run
the file just the same, but they return `true`
rather than the data, unlike Lua, where a
chunk can return its table. RBON keeps the
pleasant part and drops the execution: the
dump is strict, restricted Ruby for Items
only, and the loader is a small line-oriented
parser that knows exactly that layout and
nothing more.
