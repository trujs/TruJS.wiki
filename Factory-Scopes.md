The factory function's execution context creates the **factory's lexical scope**. The worker function's execution context creates the **worker's lexical scope**.

## Primer

**Lexical scope** is a way of describing the context in which variables are declared and accessible.

`JavaScript` lexical scopes are created at the execution context, unlike many other languages that are scoped at the block level. Every function creates a new lexical scope and adds a level to the **scope chain**.

A variable declared with either `var` or `const` are scoped to the closest containing function. Variables declared with `let` are scoped to the closest containing block, i.e. `{ block }`.

A function's scope chain begins with its own lexical scope, then travels up each containing function's lexical scope, and finally ends at the global scope. Variables at every level of the scope chain are accessible to the function at the beginning of the chain.

## In-Depth

The factory function's lexical scope is meant to create a sandboxed environment, in which any external dependency is provided rather than created to promote code decoupling.

Placing the worker function or object within the factory's lexical scope gives them access to the external dependencies provided to the factory.

The scope chain for a worker function starts within the worker function, then up to the factory, then, preferably, an intermediate name space scope, and then the global scope.

* Global scope
    * Name space root scope
        * Factory scope
            * Worker scope

To keep the **scope chain** relatively flat, place all functions within the factory's scope, and limit the worker's scope to only closures that truly require the **worker's lexical scope**.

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
        *    per worker execution. This helps
        *    keep the scope chain flat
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