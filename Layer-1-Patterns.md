|Pattern|Description|Purpose|
|:--------|:------------|:---|
|_Routine_|<td nowrap>A worker-function singleton</td>|Create a single worker function that can be called<br>1..n times|
|_Method_|A worker-function initializer|Create multiple, state-full, worker functions that<br>share the factory's scope|
|_Utility_ |A worker-object singleton|Create an object with methods and properties<br>that are shared as a dependency across multiple<br>consumers|
|_Initializer_|A worker-object initializer|Create 1..n objects that share the factory's<br>scope|
