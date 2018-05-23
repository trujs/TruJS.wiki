Dependency path notation is a method that describes how to find a dependency within an **Abstract Dependency Collection**. It provides a way to decouple the physical name space of a dependency like `TruJS.db.mySql.conn`, with an abstract name space like `db.mySql.conn`.

Rather than the _consumer _telling the IoC container what the concrete should be, this technique disconnects dependency resolution from the _consumer _and removes the need to rename factory function parameters when one concrete dependency is traded out for another.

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


| Notation | Example | Purpose |
|:--- |:--- |:--- |
| An underscore between words| `ns_factory` | Describe the hierarchy of a dependency |
| An underscore prefixing the path| `_oauth` | Start looking for the dependency in<br>the consumers name space rather than <br>the root |
| A 2..n underscore prefixing the path| `__main` | Start looking for the dependency in<br>the consumers name space, going up n<br>nodes in the dependency tree |


```javascript
workflow_step1_task1 == workflow.step1.task

controllers_login_view == controllers.login.view

views_user_edit == views.user.edit
```

Each path represent a location in a **Dependency Tree** within an **Abstract Dependency Collection**. The `controllers_login_view` path points to a dependency named `view` within the `login` name space, which is within the `controllers` name space.

To avoid unnecessarily long dependency paths, a dependency path can be prefixed with an underscore to tell the IoC container to start at the current name space rather than at the root of the tree. In the above example, if the `view` dependency, acting as a consumer, requires another dependency in the same name space called `oauth`, the dependency name `_oauth` would equate to `controllers_login_oauth`.



#### Abstract Dependency Collection



#### Dependency Tree


