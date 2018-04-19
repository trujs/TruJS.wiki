## Layer 1: Factory / Worker

**LAYER 1** is the foundation of the TruJS platform; similar to how the _class_ is the foundation to the class-base model. It uses the factory / worker pattern for encapsulation and modularity.

###### FACTORY

A **factory** is simply a function whose parameters represent external **dependencies** and whose return value is a **worker type**.

```javascript
function _Factory(dependency1, dependency2) { 

    return function Worker() {

    };
}
```

###### WORKER TYPE

If the factory returns a function, that function is called a **worker function**. If it returns an object, that object is called a **worker object**. If the factory returns anything else, then it's not a very good factory at all.

|Worker Type|Description|
|-----------|-----------|
|Worker Function|A closure that captures the factory's lexical scope|
|Worker Object  |An object that was created within the factory's lexical scope|

###### EXTERNAL DEPENDENCIES

External dependencies are passed to the factory upon execution, as function parameters. Any dependencies, would be resolved, before the factory's execution. Parameter names represent the abstract dependency, not the concrete, so the names should not use any concrete namespaces.

###### SCOPE

Anything within the factory's execution context is said to be in the **factory's lexical scope**. Anything within a worker function's execution context is said to be within the **worker's lexical scope**. Anything within a worker object method is considered to be within the worker object's **dynamic scope**.










