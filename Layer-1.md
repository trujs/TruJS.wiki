Layer 1 is the foundation of the TruJS platform; similar to how the _class_ is the foundation of the _class-based_ model. It uses the factory-worker pattern for encapsulation and modularity. External dependencies are provided, and a worker is produced, every time a factory is executed.

![factory](https://raw.githubusercontent.com/wiki/trujs/TruJS/resources/factory-diagram.svg?sanitize=true)

### Explore

* [External Dependencies](/trujs/TruJS/wiki/External-Dependencies)
* [Factory Scopes](/trujs/TruJS/wiki/Factory-Scopes)
* [Data Domain](/trujs/TruJS/wiki/Separating-the-Data-Domain)
* [Layer 1 Patterns](/trujs/TruJS/wiki/Layer-1-Patterns)

### In Depth

##### FACTORY

A **factory** is simply a function whose parameters represent external **dependencies** and whose return value is a **worker type**.

```javascript
function _Factory(dependency1, dependency2) { 

    return function Worker(param1, param2) {

    };
}
```

##### WORKER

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