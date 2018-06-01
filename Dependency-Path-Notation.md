Dependency path notation is a method to describe where a dependency can be found in a **Dependency Tree** using factory function parameter names.

#### Notation

Dependency path notation is easy to learn, it's similar to dot notation, just using underscores, with some additional functionality. Underscores are required since `JavaScript` function parameter names can't have dots in them.

Each path represents a location in a **Dependency Tree** within an **Abstract Dependency Collection**. The `controllers_login_view` path points to a dependency named `view` within the `login` name space, which is within the `controllers` name space.

To avoid unnecessarily long dependency paths, a dependency path can be prefixed with 1..n underscores to tell the IoC container to start at the current name space rather than at the root of the tree.

###### RULES

| Notation | Example | Purpose |
|:--- |:--- |:--- |
| An underscore between words| `ns_factory` | Describe the hierarchy of a dependency<br>starting at the root of the **Dependency<br>Tree** |
| An underscore prefixing the path| `_oauth` | Describe the hierarchy of a dependency<br>starting at the consumer's level of the<br>dependency tree |
| 2..n underscores prefixing the path| `__main` | Describe the hierarchy of a dependency<br>starting at the consumer's level of the<br>**Dependency Tree**, and then traversing<br>up n - 1 nodes |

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
#### Dependency Tree

A dependency tree is a collection of dependencies, with a hierarchy for organization, using abstract name spaces.

###### EXAMPLE

```json
{
    "views": {
        "login": {}
        , "user": {}
    }
    , "controllers": {
        "login": {}
        , "user": {}
    }
    , "data": {
        "login": {}
        , "user": {}
    }
}
```

#### Abstract Dependency Collection

An abstract dependency collection is a dependency tree that maps abstract name spaces to concrete values. More on this in Layer 3.