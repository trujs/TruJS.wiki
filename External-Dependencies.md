External dependencies are passed to the factory as function parameters. Each parameter represents an abstract dependency that will need to be resolved at run-time, just-in-time, before the factory function is executed.

Since parameter names represent abstract dependencies, not concrete, they should not use concrete name spaces.

###### Good
```javascript
function _Factory(fileLoader, db_conn_mySql) {

}
```

###### Not So Good
```javascript
function _Factory(TruJS_fs_fileLoader, TruJS_db_conn_mySql) {

}
```

This enables code decoupling. If a concrete dependency ever needed to be replaced, for whatever reason, there would only need to be one change, in the Abstract Dependency Tree (discussed in layer 3). 

Alternatively, if the function parameter represented a concrete name space, either then name would be left as-is (possibly causing confusion in the future), or every instance of the old name, in the code, would need to be replaced; violating the open-closed principle and inviting human error.

## Primer

###### Open-Closed Principle

The open-closed principle states that a unit should be opened to extension, but closed to alteration. To me this means rather than refactoring code, whenever there is a logic (or some other) change, a new unit is created instead, along with new unit tests.

## In-Depth

In the TruJS micro-module environment, following the open-closed principle is simple. You create a new dependency, with a new contract, new/updated logic, using new unit tests to aid in development, and finally update the dependency resolution mechanism to resolve the new dependency for every consumer.

Keeping dependencies small and concise will help reduce the amount of "rework" required when updating an application, and using abstract dependency names will reduce the amount of refactoring required to replace a dependency.

> I used to think the open-closed principle was impractical, instead I would refactor entire code sets, to increase performance, to change dependencies, etc... This would then invalidate many unit tests, which, let's face it, no one likes refactoring unit tests, so they would end up being turned off. Eventually I just stopped writing unit tests. It wasn't until I green fielded a complex product that I became aware of code-base critical mass; when you can't make a change without breaking some other part of the application.
