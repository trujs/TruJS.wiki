The factory function's execution context creates the **factory's lexical scope**. Within the factory's lexical scope are private variables and functions.

The worker function's execution context creates the **worker's lexical scope**. The worker function creates a closure that includes the factory function's lexical scope, providing access to the factory variables and functions.

## Primer

###### Lexical Scope

**Lexical scope** is a way of describing the context in which variables are declared and accessible.

`JavaScript` lexical scopes are created at the execution context, unlike many other languages that are scoped at the block level. Every function creates a new lexical scope and adds a level to the **scope chain**.

A variable declared with either `var` or `const` are scoped to the closest containing function. Variables declared with `let` are scoped to the closest containing block, i.e. `{ block }`.

###### Scope Chain

A function's scope chain begins with its own lexical scope, then travels up each containing function's lexical scope, and finally ends at the global scope. Variables at every level of the scope chain are accessible to the function at the beginning of the chain.

## In-Depth

The factory function's lexical scope is meant to create a sandboxed environment, in which any required dependency is provided, rather than created internally, to promote code decoupling.

Placing the worker function or object within the factory's lexical scope gives them access to the external dependencies provided to the factory.

The scope chain for a worker function starts within the worker function, then up to the factory, then, preferably, an intermediate name space (root) scope, and then the global scope.

To keep the **scope chain** relatively flat, place all functions within the factory's scope, and limit the worker's scope to only closures that truly require the **worker's lexical scope**.

###### Relatively Flat Scope Chain

* Global scope
    * Name space root scope
        * Factory scope
            * Worker scope

``` javascript
//starting from the global scope
// create the root scope using an IIFE
(function root() {
    //create the factory scope
    function _Factory(depend1) {
        //create the worker scope
        return function Worker(param1) {

        };
    };
});
```

###### Less Flat Scope Chain

* Global scope
    * Name space root scope
        * Factory scope
            * Worker scope
                * Inner function scope

``` javascript
//starting from the global scope
// create the root scope using an IIFE
(function root() {
    //create the factory scope
    function _Factory(depend1) {
        //create the worker scope, worker closure
        return function Worker(param1) {
            //create worker closure inner function
            function inner(num) {

            }
            inner(param1);
        };
    }
});
```

Other than the obvious readability issue, this scope chain is somewhat costly. When the interpreter executes a function it has to create a scope chain for every inner function, so that the inner functions can access the parent function's scope chain.

If the _inner_ function, in the example above, was in the factory's lexical scope instead, its scope chain would be created when the factory is executed, in effect, priming functions before they are used by the worker.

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