Anything within the _factory's execution context_ is said to be within the **factory's lexical scope**. Anything within a _worker function's execution context_ is said to be within the **worker's lexical scope**.

Anything within a _worker object method_ is considered to be within the **worker object's dynamic scope** and the **method's lexical scope**.

To help flatten the **scope chain**, place all functions within the factory's scope, and limit the worker's scope to only closures that truly require the **worker's lexical scope**.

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