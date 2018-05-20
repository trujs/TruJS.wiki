**Layer 2** describes dependencies, one of which we learned about in **Layer 1**, _factories_. 

##### Dependencies

A dependency can be anything that is needed by a consumer; including, but not limited to, JSON, HTML, CSS, SVG, image binary, and Base64 encoded assets.

A dependency is generally contained in it's own file, prior to compilation. This allows the editor to use the appropriate syntax highlighting, type ahead, or other encoding specific visualization or aid.

##### Contract

A dependency should have a _contract_, whether is exists in gray matter or extensively documented. The contract explains what the dependency's purpose is, what inputs it expects, potentially any outputs, and any external dependencies required.

```javascript
/**
* Description of what the factory's purpose is
* @factory
* @dependency {function} depend1 A function that performs some task
* @dependency {object} depend2 An object that holds the factory's configuration
*/
/**[@dependencies({
      "depend1": ["Ns.path._Task",[]]
    , "depend2": ["Ns.path.Config",[],false]
})]*/
function _Factory(depend1, depend2) {

    /**
    * @worker
    * @param {object} param1 A worker parameter
    * @returns {boolean} success
    */
    return function Worker(param1) {

    };
}
```