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