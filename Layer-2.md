**Layer 2** describes dependencies, one of which we learned about in **Layer 1**, the _factory_. 

##### Dependencies

A dependency can be anything that is needed by a consumer; including, but not limited to, JSON, HTML, CSS, SVG, image binary, and Base64 encoded assets.

A dependency is generally contained in it's own file, prior to compilation. This allows the editor to use the appropriate syntax highlighting, type ahead, or other encoding specific visualization or aid.

##### Contract

A dependency should have a _contract_, whether is exists in gray matter or extensively documented. The contract explains what the dependency's purpose is, what inputs it expects, potentially any outputs, and any external dependencies required.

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

In the example above, using modified JSDoc notation, the factory's contract shows:

* The factory's description
* Some information about the factory; its a singleton
* Explanation of required dependencies
* The worker's description
* Some information about the worker; its a synchronous function
* The worker's parameters
* The worker's return value

We can tell from the contract, programmatically, that this factory is meant to be ran once (singleton), requires two dependencies (depend1, depend2), and returns a worker function.

This is fairly superficial until we add document generation. 