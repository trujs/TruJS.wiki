**Coding to a Contract** in the TruJS platform can be anything from having an idea that lives solely in gray matter, to an extensively planned and documented design.

The idea is to think about a dependency as a separate and distinct asset. It exists to perform a specific task, regardless of where it is used, who is using it, or how it is being used. 

This information is needed to author effective unit tests, can identify areas of high complexity, and helps establish a list of external dependencies.

* Purpose
* External Dependencies
* Inputs
* Output

Coding to a contract is, somewhat, implemented intrinsically by the factory-worker pattern. The factory function conveys dependency requirements, although slightly rudimentarily, using the parameter names. The factory name helps describe what the factory's purpose is; though descriptive, future proof names are hard to come by (at least for me).

###### EXAMPLE

```javascript
/**
* A description of the factory's purpose
* @factory
* @singleton
* @dependency {function} depend1 A function that performs some task
* @dependency {object} depend2 An object that holds the factory's configuration
*/
function _Factory(depend1, depend2) {

    /**
    * Worker description
    * @worker
    * @synchronous true
    * @param {object} param1 A worker function parameter
    * @returns {boolean} success
    */
    return function Worker(param1) {

    };
}
```

In the code above, using modified JSDoc notation, the factory's contract shows:

* The factory's description
* Some information about the factory; it's a singleton
* Explanation of required dependencies
* The worker's description
* Some information about the worker; its a synchronous function
* The worker's parameters
* The worker's return value

We can tell from the contract, programmatically, that this factory is meant to be ran once (singleton), requires two dependencies (depend1, depend2), and returns a worker function. That the worker is a synchronous function (synchronous true) and has a single parameter (param1). Finally, the worker returns a boolean value.