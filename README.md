# xl-event

Typed events with any number of listeners for [xlang](https://github.com/hasirciogluhq/xlang).

[![ci](https://github.com/hasirciogluhq/xl-event/actions/workflows/ci.yml/badge.svg)](https://github.com/hasirciogluhq/xl-event/actions/workflows/ci.yml)

## Install

```bash
xl pkg add github.com/hasirciogluhq/xl-event
xl pkg install
```

## Usage

```xlang
from "std" import println
from "github.com/hasirciogluhq/xl-event" import Event

struct Resize {
    width: i32
    height: i32
}

fn redraw(size: *Resize) { println("redraw at {}x{}", size.width, size.height) }

@entry fn main() -> i32 {
    local resized = Event<Resize>()
    local id = resized.on(redraw)
    resized.once(|size: *Resize| { println("first resize") })

    resized.emit(&Resize { width: 80, height: 24 })
    resized.off(id)
    return 0
}
```

A listener is a function or a closure that takes a pointer to the value.

| `Event<T>` | |
|---|---|
| `on(f)` | calls `f` on every `emit`; returns an id |
| `once(f)` | the same for the next `emit` only |
| `off(id)` | removes a listener; false when it was not there |
| `emit(&value)` | calls the listeners in the order they were added and returns how many there were |
| `clear()`, `length()` | removes all of them; counts them |

### Events by name

`Emitter<T>` is for names that are only known at run time. Its methods take the name first:

```xlang
local keys = Emitter<Key>()
local id = keys.on("up", moveUp)
keys.emit("up", &key)
keys.off("up", id)
```

`keys.event("up")` is the `Event` behind a name.

### Good to know

- `emit` calls the listeners in the thread that emits and returns when all of them have.
- Listeners may add and remove listeners, themselves too, and emit again. One that is added while an event is emitted waits for the
  next `emit`; one that is removed is not called any more.
- A closure reads the variables around it in place, so they must live as long as the listener. `move |x| { ... }` takes copies.
- There is no lock: guard an event with a `Mutex` when several threads use it.

## Development

```bash
xl test                          # unit tests
xl run examples/demo.xl          # the examples above
test/run.sh <xlc> <stdlib dir>   # what CI runs
```

CI runs the tests on Linux (x86-64, arm64) and Windows x86-64 with the newest `xlc` and stdlib releases.

Releases are made by [release-please](https://github.com/googleapis/release-please) from
[Conventional Commits](https://www.conventionalcommits.org/) on `main`. Merging its release pull request writes `CHANGELOG.md`, tags
the commit and creates the GitHub release.

## License

Apache 2.0
