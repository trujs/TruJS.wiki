_[Layers Overview](./layers-overview)_

## Layer 1: Factory-Worker

**LAYER 1** is the foundation of the TruJS platform; similar to how the _class_ is the foundation of the _class-based_ model. It uses the factory-worker pattern for encapsulation and modularity.

##### FACTORY

A **factory** is simply a function whose parameters represent external **dependencies** and whose return value is a **worker type**.

```javascript
function _Factory(dependency1, dependency2) { 

    return function Worker(param1, param2) {

    };
}
```

Notice the use of an underscore for the factory function name above; __Factory_. This allows the factory and worker functions to share the same name, one with an underscore and one without. This helps with determining the execution context during troubleshooting.

```javascript
function _PathParser() {

    return function PathParser() {

    };
}
```

##### WORKER

If the factory returns a function, that function is called a **worker function**. If it returns an object, that object is called a **worker object**. If the factory returns anything else, then it's not a very good factory at all.

###### WORKER PATTERNS 

|Worker Type|Description|
|:-----------|:-----------|
|_Worker Function_|A closure that captures the factory's lexical scope|
|_Worker Object_  |An object that was created within the factory's lexical scope|

###### WORKER FUNCTION
```javascript
function _Factory(dependency1, dependency2) { 

    return function Worker() {

    };
}
```

###### WORKER OBJECT
```javascript
function _Factory(dependency1, dependency2) { 

    return Object.create(null, {
        "prop": {
            "enumerable": true
            , "value": 2
        }
        , "method": {
            "enumerable": true
            , "value": function () {}
        }
    });
}
```

##### MULTIPLICITY

A factory could be considered either an _initializer_ or a _singleton_. If the factory is meant only to produce one worker, it is considered a **singleton**. Otherwise the factory is meant to produce more than one worker and is considered an **initializer**.

##### CONSUMER

##### EXTERNAL DEPENDENCIES

External dependencies are passed to the factory upon execution, as function parameters. Parameter names represent the abstract dependency, not the concrete, so the parameters should not use any concrete names; i.e. with namespaces. This promotes code decoupling.

###### GOOD
```javascript
function _Factory(fileLoader, db_conn_mySql) {

}
```

###### NOT SO GOOD
```javascript
function _Factory(TruJS_fs_fileLoader, TruJS_db_conn_mySql) {

}
```

###### DEPENDENCY PATH NOTATION

Even though the dependency names used by a factory shouldn't be tied to namespaces, they can have a fully qualified abstract path; e.g. "db_conn_mySql". Use underscores similar to how you use dot notation, a single underscore represents a path separator.

##### SCOPE

Anything within the factory's execution context is said to be in the **factory's lexical scope**. Anything within a worker function's execution context is said to be within the **worker's lexical scope**. Anything within a worker object method is considered to be within the worker object's **dynamic scope**.

