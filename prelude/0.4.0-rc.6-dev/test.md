---
package: prelude
version: "0.4.0-rc.6-dev"
source: test.kex
title: Test
entities:
  - { kind: function, name: "describe" }
  - { kind: function, name: "it" }
  - { kind: function, name: "before" }
  - { kind: function, name: "after" }
  - { kind: function, name: "assert" }
---

# Test

The built-in test functions: `describe`, `it`, `before`, `after` and the assertions.

They are always in scope and need no separate runner. Write a test file and run it with `kex`:

```kex
describe "arithmetic" do
  it "adds numbers" do
    assert(1 + 1 == 2)
  end

  it "multiplies numbers" do
    Assert.equal(3 * 4, 12)
  end
end

$ kex my_test.kex
arithmetic
  ✓ adds numbers
  ✓ multiplies numbers

2 passed, 0 failed
```

Output is indented by `describe` depth. The first failing assertion ends its test and marks it failed; the other tests still run.

A file named `<name>.spec.kex` loads the declarations of `<name>.kex` beside it, so a spec needs no import.

## function `describe`

```kex
describe(label: String, block: Block<Result<Void, Any>>) -> Void
```

Groups related test cases under a label and runs them.

The block runs at once. `describe` blocks nest, and the output is indented to match.

**Parameters**

  - `label` — what this group is about
  - `block` — the tests, and any nested groups

**Examples**

```kex
describe "String" do
  describe "count" do
    it "returns the character count" do
      assert("hello".count == 5)
    end
  end
end
```

## function `it`

```kex
it(label: String, block: Block<Result<Void, Any>>) -> Void
```

Defines a single test case and runs it.

A failed assertion, or anything else that fails inside the block, marks the test failed and the rest of the suite carries on. A `.try` that fails in the block fails the test too, so the body needs no `Ok` or `rescue`.

**Parameters**

  - `label` — what this case establishes, phrased as a claim
  - `block` — the case body

**Examples**

```kex
it "returns true for even numbers" do
  assert(2.even?)
  assert(!3.even?)
end
```

_One behaviour per case_

```kex
it "trims leading whitespace" do
  Assert.equal("  hi".trim, "hi")
end

it "trims trailing whitespace" do
  Assert.equal("hi  ".trim, "hi")
end
```

## function `before`

```kex
before(block: Block<Result<Void, Any>>) -> Void
before(block: Atom) -> Block<Result<Void, Any>> -> Void
```

Registers setup to run before the current group's tests.

`before { ... }` and `before(:each) { ... }` run before every test in the group; `before(:all) { ... }` runs once before the group's first test, following RSpec's scope convention.

**Parameters**

  - `block` — the setup to run

**Examples**

```kex
describe "the parser" do
  before do
    Mock.FS.File("input.txt", "one\ntwo\n")
  end

  it "reads two lines" do
    Assert.equal(FS.File.readLines("input.txt").or([]).count, 2)
  end
end
```

## function `after`

```kex
after(block: Block<Result<Void, Any>>) -> Void
after(block: Atom) -> Block<Result<Void, Any>> -> Void
```

Registers cleanup to run after the current group's tests.

Runs after every test, whether it passed or failed. Inner groups' hooks run before outer ones.

**Parameters**

  - `block` — the cleanup to run

**Examples**

```kex
after do
  FS.File.delete("tmp/out.txt")
end
```

## function `assert`

```kex
assert(value: Bool) -> Bool
assert(value: Bool) -> String -> Bool
```

Fails the enclosing `it` when `value` is `false`.

The `Assert` functions are built on it. Prefer them where one fits, since their failure message shows the values involved.

**Parameters**

  - `value` — the condition that must hold

**Returns**: the value, when it held

**Examples**

```kex
assert(42 == 42)
assert("hello".count == 5)
```
