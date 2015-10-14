Welcome to the panda-9000 wiki!

## Helpers Reference

### Task Context

#### source

Description of the source of an asset. May include `path`, `extension`, `name`, and `content` attributes.

#### target

Description of the target of an asset. May include `path`, `extension`, `name`, and `content` attributes.

#### path

The path of a source or target or the relative path of an asset (independent of source or target).

#### extension

The extension of a source or target, including the period. Ex: `.jpg`.

#### name

The name of a source or target.

#### content

The content associated with a source or target.

#### stream

A stream associated with a source or target.

### Helpers

#### glob _directory, pattern_

Returns an reactor producing contexts with source descriptions corresponding to the given directory and glob pattern. Often used to start a reactive flow.

```coffee
go [
  glob "src", "**/**.coffee"
  map compileCoffee
  map writeFile "lib"
]
```

#### readFile _directory_, _context_

Read a file based on the given directory and `source` property of the given context. 

#### writeFile _directory_, _context_

Write a file based on the given directory a `target` property of a given context.

#### compileJade _context_

Compile a Jade asset described by the source property of the given context.

Sets the `target` property of the context, including the `content` property.

#### compileStylus _context_

Compile a Stylus asset described by the source property of the given context.

Sets the `target` property of the context, including the `content` property.

#### compileCoffee _context_

Compile a CoffeeScript asset described by the source property of the given context.

Sets the `target` property of the context, including the `content` property.

#### watchFile _context_

Watch the file described by the `source` property of the given context. Returns a reactor that produces values whenever the file changes.