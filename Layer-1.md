_[Layers Overview](./layers-overview)_

## Layer 1: Factory / Worker

**LAYER 1** is the foundation of the TruJS platform; similar to how the _class_ is the foundation to the class-base model. It uses the factory / worker pattern for encapsulation and modularity.

###### FACTORY

A **factory** is simply a function whose parameters represent external **dependencies** and whose return value is a **worker type**.

```javascript
function _Factory(dependency1, dependency2) { 

    return function Worker(param1, param2) {

    };
}
```

Notice the use of an underscore for the factory function name above (_Factory). This is so the factory and worker functions can share the same name, one with an underscore and one without. I've found this makes it easier to determine the context when troubleshooting issues. 

```javascript
function _PathParser() {

    return function PathParser() {

    };
}
```

###### WORKER TYPE

If the factory returns a function, that function is called a **worker function**. If it returns an object, that object is called a **worker object**. If the factory returns anything else, then it's not a very good factory at all.

|Worker Type|Description|
|-----------|-----------|
|Worker Function|A closure that captures the factory's lexical scope|
|Worker Object  |An object that was created within the factory's lexical scope|

**WORKER FUNCTION**
```javascript
function _Factory(dependency1, dependency2) { 

    return function Worker() {

    };
}
```

or

**WORKER OBJECT**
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

###### EXTERNAL DEPENDENCIES

External dependencies are passed to the factory upon execution, as function parameters. Parameter names represent the abstract dependency, not the concrete, so the parameters should not use any concrete names; i.e. with namespaces. This promotes code decoupling.

_GOOD_
```javascript
function _Factory(fileLoader, db_conn_mySql) {

}
```

_NOT SO GOOD_
```javascript
function _Factory(TruJS_fs_fileLoader, TruJS_db_conn_mySql) {

}
```



###### DEPENDENCY PATH NOTATION



###### SCOPE

Anything within the factory's execution context is said to be in the **factory's lexical scope**. Anything within a worker function's execution context is said to be within the **worker's lexical scope**. Anything within a worker object method is considered to be within the worker object's **dynamic scope**.










