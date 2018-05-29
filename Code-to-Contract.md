**Coding to a Contract** in the TruJS platform can be anything from having an idea that lives solely in gray matter, to an extensively planned and documented design.

The idea is to think about a dependency as a separate and distinct asset. It exists to perform a specific task, regardless of where it is used, who is using it, or how it is being used. It's a sand-boxed, micro-environment, in which external dependencies are supplied rather than generated internally.

The contract can describes:

* Purpose
* Attributes
* Dependencies
* Inputs
* Outputs

#### Code Documenting Itself

Having descriptive names is a great start, but there are limitations when using this method by itself. Names that make sense one week can be totally nonsensical the next (it's all about frame of mind). What is intuitive and common sense to one developer might not work for another. Using super descriptive names increase characters and reduces readability.

#### Structured Comments

Using structured comments, like JSDoc notation, can help everyone; current you, future you, other developers, technical writers, etc... The comments fulfill an immediate need, providing meta data to those reading the code, but also enables programmatic collection of meta data for document generation and analysis.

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