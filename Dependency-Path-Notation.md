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

Dependency path notation is easy to learn, it's similar to dot notation, just using underscores, with some additional functionality. The use of underscores is required since `JavaScript` function parameter names can't have dots in them.

Each path represent a location in a **Dependency Tree** within an **Abstract Dependency Collection**. The `controllers_login_view` path points to a dependency named `view` within the `login` name space, which is within the `controllers` name space.

To avoid unnecessarily long dependency paths, a dependency path can be prefixed with 1..n underscores to tell the IoC container to start at the current name space rather than at the root of the tree.

###### RULES

| Notation | Example | Purpose |
|:--- |:--- |:--- |
| An underscore between words| `ns_factory` | Describe the hierarchy of a dependency<br>starting at the root of the **Dependency<br>Tree** |
| An underscore prefixing the path| `_oauth` | Describe the hierarchy of a dependency<br>starting at the consumer's level of the<br>dependency tree |
| 2..n underscores prefixing the path| `__main` | Describe the hierarchy of a dependency<br>starting at the consumer's level of the<br>**Dependency Tree**, and then traversing up<br>n - 1 nodes |

###### EXAMPLES

```javascript

//simple hierarchy starting from the root
ns_workflow_step1_task1 == ns.workflow.step1.task1
views_user == views.user
controllers_login_view == controllers.login.view

//starting from the ns_workflow_step1_task1 name space
_task2 == ns.workflow.step1.task2
__step2_task1 == ns.workflow.step2.task1
___controllers_user == ns.controllers.user
```