Dependency path notation is a method that describes how to find a dependency within an abstract dependency collection. It provides a way to decouple the physical name space of a dependency `TruJS.db.mySql.conn`, with an abstract name space `db.mySql.conn`.

Rather than the consumer telling the IoC container what the concrete should be, this technique disconnects dependency resolution from the consumer and removes the need to rename factory function parameters when one concrete dependency is traded out for another.

For example, in the code below, we decide that the `TruJS_workflow` steps need to be traded out for custom steps in the `MyApp_workflow` name space. We would need to update the factory function in four places, violating the open/closed principle.

```javascript
function _Start(TruJS_workflow_step1, TruJS_workflow_step2) {
    
    return function Start(data) {
        return 
        TruJS_workflow_step1(data)
        .then(function (results) {
            return TruJS_workflow_step2(results);
        });
    };
}
```

#### Notation

Dependency path notation is easy to learn, it's the same as dot notation, just using underscores. This is required since `JavaScript` function parameter names can't have dots in them.

#### Abstract Dependency Collection

