## Layer-1 Patterns

|Pattern|Description|Purpose|
|:--------|:------------|:---|
|_Routine_|A worker-function singleton|Create an executable grouping of functionality that can be called 1..n times without side effects|
|_Method_|A worker-function initializer|
|_Utility_ |A worker-object singleton|Create an object with methods and properties that are shared as a dependency across multiple consumers|
|_Initializer_|A worker-object initializer|Create 1..n objects that share a common scope, the factory scope|
