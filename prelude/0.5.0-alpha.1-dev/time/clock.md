---
package: prelude
version: "0.5.0-alpha.1-dev"
source: time/clock.kex
title: Time
entities:
  - { kind: module, name: "Time" }
---

# Time

## module `Time`



## module `Time.Clock`

The clock, which every function that needs the current instant reads.

`Time.now`, `Date.today` and `DateTime.utcNow` all read it, so replacing it changes what all of them see. The replacement applies to a block: it reaches every call made inside the block and every process started there, it can be nested, and it ends with the block. That makes code that calls `Date.today()` testable:

```kex
with Time.Clock = Mock.Clock { at: DateTime.parse("2026-07-30T14:03:00Z").try } do
  Date.today().iso   # always "2026-07-30"
end
```

`now` is its only function. The instant it returns carries the local offset, so it also says which zone the machine is in. `Mock.Clock` is a ready-made replacement, and any record that implements `now` can be one.

### `now` (foul)

```kex
now -> DateTime
```

Returns the current instant, with this machine's current UTC offset.

**Returns**: the current instant
