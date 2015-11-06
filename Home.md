Welcome to the Panda-9000 wiki.

The Panda 9000 is a reactive task framework, similar to Gulp or Grunt, except built on top of the Fairmont functional reactive programming (FRP) library.

[Helpers Reference](#helpers-reference)
- [Motivation](#motivation)
- [Design](#design)
- [Task Context](#task-context)
- [Helpers](#helpers)

## Motivation

Functional reactive programming provides a strong basis for composing collection operations. This can trivially be extended to handle asset pipelines. For example, here is a reactive flow, without any pipeline-specific code, for compiling Jade assets into HTML.

```coffee
go [
  glob "**/*.jade"
  map (path) -> jade.compileFile path
  map apply
]
```

We can build on this by adding task helpers (ex: `compileJade`) and task dependency analysis. We no longer need a separate set of abstractions for defining tasks.

## Design

Panda-9000 adds three pieces to the FRP foundation provided by Fairmont:

- reusable task helpers, for common actions like compiling Jade templates

- a task runner, which takes into account task dependencies

- a shared context object that allows helpers to interoperate

Tasks are typically defined as flows that include one or more helpers, each of which updates the context object. So a compilation helper might set the `target.content` property of the context object, which, in turn, is used by a helper that writes the content to a file.

### Context Objects And Side Effects

Helpers update the context object instead of returning a value. Put another, they have side effects, which we rely on in subsequent helpers in the flow.

Side effects are generally bad. Relying on them is even worse. However, there are also exceptions to every rule. Iterators in JavaScript rely on the side effect of advancing the iteration on each call to `next`. That is, the iterator itself changes state with each call and the new state is not part of the return value. In this case, the side effect is both intuitive and well-defined.





## Helpers Reference

Panda-9000 Helpers are simply functions that take a task context as an argument and, optionally, modify it. They do not need to return the context as a result: the updated context _is_ the result.<sup><a href="#1">1</a></sup>

Some helpers may require properties be set on a task context before they will run.
Others guarantee that certain properties will be set.

### Task Context

#### source

Description of the source of an asset. May include `path`, `extension`, `name`, and `content` attributes.

#### target

Description of the target of an asset. May include `path`, `extension`, `name`, and `content` attributes.

#### path

The path of a source or target or the relative path of an asset (independent of source or target).

When used as a relative path, the extension is not included. This is so that subsequent helpers can construct a new (target) path using the relative path.

##### Example 

- The `glob` helper sets the `source` property (including the `path` of the source), but also sets the `path` of the context itself to the relative path to a given directory

- The `compileJade` helper sets the `target.content` to the result of the compilation and the `target.extension` to `.html`

- Finally, the `writeFile` helper sets the `target.path` by joining a given directory, the relative path, and the extension

#### directory

The directory of a source or target.

#### name

The name of a source or target.

#### extension

The extension of a source or target, including the period. Ex: `.jpg`.

#### content

The content associated with a source or target.

#### stream

A stream associated with a source or target.

### Helpers

#### glob _directory, pattern_

Returns an reactor producing contexts with source descriptions corresponding to the given directory and glob pattern. Often used to start a reactive flow.

Sets: `path`, `source.path`, `source.directory`, `source.name`, `source.extension`

##### Example

```coffee
go [
  glob "src", "**/**.coffee"
  map compileCoffee
  map writeFile "lib"
]
```

#### readFile _context_

Read a file based on the `source` property of the given context. 

Requires: `source.path`

Sets: `source.content`

#### writeFile _directory_, _context_

Write a file based on the given directory and the `target` property of a given context.

Requires: `target.content` with either `target.path` or `path` and `target.extension`

Sets: `target.content` and, if necessary, `target.path`

#### compileJade _context_

Compile a Jade asset described by the `source` property of the given context.

Requires: `source.content` or `source.path` (from which to read the content)

Sets: `target.content`, `target.path`

#### compileStylus _context_

Compile a Stylus asset described by the source property of the given context.

Sets the `target` property of the context, including the `content` property.

#### compileCoffee _context_

Compile a CoffeeScript asset described by the source property of the given context.

Sets the `target` property of the context, including the `content` property.

#### watchFile _context_

Watch the file described by the `source` property of the given context. Returns a reactor that produces values whenever the file changes.