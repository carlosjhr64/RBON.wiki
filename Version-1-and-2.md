# Version 1 and 2

RBON `1.0.261217` came out on 2026-12-17 and
`2.0.261218` followed the next day, so this
is not really a migration page. Nobody had
time to build much on 1.0. It is a page about
what the two versions believe, because they
do believe slightly different things, and you
might prefer either one.

## What did not change

The format itself is the same. A file that
2.0 dumps loads in 1.0, and most of what 1.0
dumps loads in 2.0 — the exceptions are the
new limits below. Both versions already
shared the safety work:

- Loading never runs Ruby. No `eval`, no
  `require`, no interpolation.
- Strings are UTF-8, and invalid or non-UTF-8
  input is an error rather than a silent
  conversion.
- Unknown or truncated escapes, non-finite
  Floats, leading zeros, duplicate keys, and
  keys outside the ASCII pattern are errors.
- An empty or comment-only file loads as
  `nil`, cycles raise instead of hanging, and
  `rbon/dump` and `rbon/load` can each be
  required on their own.
- Error messages about untrusted input are
  capped and escaped, so a bad file cannot
  produce an unbounded message or smuggle
  raw terminal escapes into your log.

## What 2.0 added: bounds

Version 1 had one limit, `max_depth:`, and it
defaulted to 16. Everything else about a
value was as large as the file wanted: a
String could run to thousands of lines, an
Integer could have a million digits, and Load
would convert that Integer whole before
deciding anything about it.

Version 2 bounds the scalars too, with the
same defaults on dump and load:

| Limit | Default | Bounds |
| --- | --- | --- |
| `max_depth` | 10 | nested Arrays and Hashes |
| `max_line_length` | 80 | characters per String line |
| `max_lines` | 50 | lines within a String |
| `max_key_length` | 24 | key or Symbol characters |
| `max_int` | `2**31 - 1` | Integer absolute value |

The string limits are sized for a classic
80x50 of content inside a 132x60 terminal
editor: indent, key, and an 80-character
value still fit the width. Numeric tokens
also get a length check before any
conversion, so rejecting a million-digit
Integer costs almost nothing.

Two structural changes came along. Configured
`Dump` and `Load` instances are now stateless
and reusable, including across threads and
through an IO that re-enters the same dumper;
in 1.0 an instance carried its call's state
and was not meant to be shared. And a
duplicate Hash key is now reported before its
value is parsed, so the error names the real
problem first.

Container breadth and overall file size are
still yours to set in both versions. RBON
bounds nesting and scalars; how many entries
your application is willing to read is an
application decision.

## Why you might prefer 1.0

The defaults are honest config-file defaults,
and real config files sometimes break them.
A long URL or a shell command string past 80
characters is an ordinary value — RBON's own
test fixtures carry a 104-character `wget`
command, and they do not load at 2.0 defaults.

You can raise any limit per call or per
instance, so 2.0 never locks you out of your
own data. But if your config is full of long
commands and you would rather not pass
`max_line_length:` everywhere, or if your
data genuinely nests past 10 and you like the
old depth of 16, 1.0 asks fewer questions.
It still will not execute anything.

```ruby
# 2.0, with room for long commands:
RBON.load(text, max_line_length: 200)

# Or pin 1.0 and skip the bounds:
# gem 'rbon', '~> 1.0'
```

## Why you might prefer 2.0

If the file comes from somewhere you do not
fully trust — a user, a download, another
team's script — the bounds are the point.
Load rejects oversized scalars cheaply,
before converting them, and the values that
do come back are small enough to reason
about. Stateless instances also mean a
long-running program can configure one dumper
and one loader and share them, which 1.0
could not promise.

## The one breaking name

`RBON::Dump::DEFAULT_MAX_DEPTH` and
`RBON::Load::DEFAULT_MAX_DEPTH` are gone in
2.0, replaced by `DEFAULTS` hashes holding
all five limits. Ordinary calls —
`RBON.dump(items)`, `RBON.load(text)`,
`Dump.new(tab: "\t")`, `max_depth:` keywords —
work the same way in both versions. Code that
named the old constant, or that relied on
unbounded scalars, is the code the major bump
is warning.
