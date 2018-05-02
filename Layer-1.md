## Factory-Worker

Layer 1 is the foundation of the TruJS platform; similar to how the _class_ is the foundation of the _class-based_ model. It uses the factory-worker pattern for encapsulation and modularity.

![factory](https://raw.githubusercontent.com/wiki/trujs/TruJS/resources/factory-diagram.svg?sanitize=true)

#### FACTORY

A **factory** is simply a function whose parameters represent external **dependencies** and whose return value is a **worker type**.

```javascript
function _Factory(dependency1, dependency2) { 

    return function Worker(param1, param2) {

    };
}
```

Notice the use of an underscore for the factory function name above; __Factory_. This allows the factory and worker functions to share the same name, one with an underscore and one without. This helps in determining the execution context during troubleshooting.

```javascript
function _PathParser() {

    return function PathParser() {

    };
}
```

#### WORKER

If the factory returns a function, that function is called a **worker function**. If it returns an object, that object is called a **worker object**. If the factory returns anything else, then it's not a very good factory at all.

###### Worker Patterns 

|Worker Type|Description|
|:-----------|:-----------|
|_Worker Function_|A closure that captures the factory's lexical scope|
|_Worker Object_  |An object that was created within the factory's lexical scope|

###### Worker Function
```javascript
function _Factory(dependency1, dependency2) { 

    return function Worker() {

    };
}
```

###### Worker Object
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

## External Dependencies

External dependencies are passed to the factory as function parameters. Parameter names represent the abstract dependency, not the concrete, so the parameters should not use any concrete names; i.e. with namespaces. This promotes code decoupling.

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

###### DEPENDENCY PATH NOTATION

Even though the dependency names used by a factory shouldn't be tied to namespaces, they can have a fully qualified abstract path; e.g. "db_conn_mySql". Use underscores similar to how you use dot notation, a single underscore represents a path separator.

`db_conn_mySql` === `db.conn.mySql`.

## Consumer

Anything that uses the factory as a dependency is considered a consumer of the factory. The consumer decides the concrete parameter values that will be used for the factory execution.

The consumer can use the factory's contract to determine the concretes or they can be statically assigned by the developer.

## Scope

Anything within the factory's execution context is said to be within the **factory's lexical scope**. Anything within a worker function's execution context is said to be within the **worker's lexical scope**.

Anything within a worker object method is considered to be within the worker object's **dynamic scope**.

###### Factory and Worker Function Scopes
```javascript
/**
* @factory
*/
function _PathParser(depend1, depend2) {
    /*
    * Factory lexical scope
    *   - Private Constants
    *   - Private Variables
    *   - Private Functions
    *   
    *   - The factory lexical scope is created
    *     every time the factory function is 
    *     called.
    *     
    ************************ */
    
    /**
    * @worker
    */
    return function PathParser(param1, param2) {
        /*
        * Worker lexical scope
        *  - The worker lexical scope is created
        *    every time the worker function is
        *    called.
        *
        *  - Only add functions and variables
        *    to the worker lexical scope if an 
        *    instance of said asset is required
        *    per worker execution.
        *    
        ************************ */
    };
}
```

###### Worker Object Scopes
```javascript
/**
* @factory
*/
function _PathInit(depend1, depend2) {
    /*
    * Factory lexical scope
    *   - Private Constants
    *   - Private Variables
    *   - Private Functions
    *   
    *   - The factory lexical scope is created
    *     every time the factory function is 
    *     called.
    *     
    ************************ */
    
    /**
    * @worker
    */
    return Object.create(null, {
        "method": {
            "enumerable": true
            , "value": function (methodParam1) {
                /*
                * Worker object dynamic scope
                * 
                * Method lexical scope
                */
            })
        }
    });
}
```

