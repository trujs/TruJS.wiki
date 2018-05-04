An interesting pattern emerges when you replace the class-base model with the factory-worker model; the data domain is separated from the logic.

The factory-worker model assumes the responsibility for 2/3 of what the class-based model does, leaving behind public properties (and inheritance). A property could be thought of as a simple _key-value pair_, and a grouping of properties a _collection_. In `JavaScript` a generic object is a just that, a collection.


###### COLLECTION
```json
{
    "key1": "value1"
    , "key2": "value2"
    , "key3": "value3"
}
```

This results in an application's **logic** being contained within the factories, and its **data** in generic collections. One _can_ exist without the other.

###### CLASS-BASED
* Constructor
* Private fields
* Private functions
* Public methods
* **_Public properties_**
* **_Inheritance_**

###### FACTORY-WORKER
* Factory Execution
* Factory-Scoped Variables
* Factory-Scoped Functions
* Worker

_static assets are omitted for simplicity, but are replaced with the factory-worker model_

![data-domain-diagram](https://raw.githubusercontent.com/wiki/trujs/TruJS/resources/data-domain-diagram.svg?sanitize=true)
