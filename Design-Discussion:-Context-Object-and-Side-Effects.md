Helpers update the context object instead of returning a value. Put another way, they have side effects, which we rely on in subsequent helpers in the flow. Side effects are generally bad. Relying on them is even worse. So it's worth exploring why we chose this approach.

## Exceptions To Every Rule

Side-effects are bad. But there are exceptions to every rule. For example, iterators in JavaScript rely on side effects. The iterator object changes state with each call to `next`. And this new state is not part of the return value. And the side effect here both simplifies iterators and makes them more performant.

## Modularity and Composability

In our case, the main advantage is modularity. With any reactive flow, we are basically composing functions. The return value from one function is passed as an argument to the next. If we want to maximize the number of ways we can compose functions, each function in our pipeline must return _all_ the values that another function might need.

For example, asset compilation functions naturally would return only the result of the compilation. But that makes it difficult to compose them with functions that write those results to a file because those functions need to determine the path of the file.

## An Assembly-Line 

Rather than tacitly imbue each function with knowledge of the other functions with which it may be composed, we instead take an assembly-line approach. Each function takes and returns a context object and optionally augments the context object. This allows for all meaningful compositions.

## Trade-Offs

This modularity unfortunately comes at the expense of introducing side-effects. We can (and plan to) add guards to ensure that no helpers are invoked with a context object that doesn't satisfy its requirements. To go back to our helper that writes the result of a compilation to a file, obviously such a result must first exist in the context object.

## Minimizing The Risks

Fortunately, we have a great way to do this with multi-methods. We can simply define predicates that assert that the context object must have given properties and even that those properties have given types. For example, the `writeFile` helper needs a `target.content` and either `target.path` or `path` properties. We know the `target.content` property must either be a string or a readable stream. And so on.