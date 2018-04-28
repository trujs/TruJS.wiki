|Pattern|Description|Purpose|
|:--------|:------------|:---|
|_Routine_|A worker-function singleton|Create a single worker function that can be called 1..n<br>times|
|_Method_|A worker-function initializer|Create multiple, state-full, worker functions that share the<br>factory's scope|
|_Utility_ |A worker-object singleton|Create an object with methods and properties that are<br>shared as a dependency across multiple consumers|
|_Initializer_|A worker-object initializer|Create 1..n objects that share the factory's scope|
