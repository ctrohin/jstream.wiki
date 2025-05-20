# What is jstreams?
jstreams is a Python library aiming to replicate the following:
- Java [Streams](https://github.com/ctrohin/jstream/wiki/Streams-API) and [Optional](https://github.com/ctrohin/jstream/wiki/Opt) functionality.
- a basic [ReactiveX](https://github.com/ctrohin/jstream/wiki/ReactiveX) implementation
- a minimal replication of Java's vavr.io [Try](https://github.com/ctrohin/jstream/wiki/Try)
- a [dependency injection](#dependency-injection-container) container
- functional [pattern matching](https://github.com/ctrohin/jstream/wiki/Match) (similar to vavr.io's `Match` -> `Case`)
- looping threads as well as JavaScript-like [timer and interval](https://github.com/ctrohin/jstream/wiki/Threads-and-timers) functionality
- a simple [state management](https://github.com/ctrohin/jstream/wiki/State) API
- a [task scheduler](https://github.com/ctrohin/jstream/wiki/Scheduler) with support for decorated functions and on-demand scheduling
- an [eventing](https://github.com/ctrohin/jstream/wiki/Eventing) framework that supports event publishing an subscribing
- [annotations](https://github.com/ctrohin/jstream/wiki/Decorators) such as `@builder`, `@setter`, `@getter`, `@synchronized` and `@synchronized_static`, `@required_args`, `@validate_args`,`@default_on_error` for reducing boilerplate code
The library is implemented with type safety in mind.
- object [serialization](https://github.com/ctrohin/jstream/wiki/Serialization) to JSON objects decorators and utility functions (similar to Java's Jackson library)

# Installation
Use the package manager [pip](https://pip.pypa.io/en/stable/) to install jstreams.
```bash
pip install jstreams
```

# Examples
If you wish to check out some example integrations you can visit the [examples](https://github.com/ctrohin/jstream/tree/master/examples) repo, or the [integration tests](https://github.com/ctrohin/jstream/tree/master/tests_integration) repo.


