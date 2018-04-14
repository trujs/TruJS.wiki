## Layer 1: Factory / Worker

**LAYER 1** is the foundation of the TruJS platform. It uses the factory / worker pattern for encapsulation and modularity. 

A **factory** is simply a function whose parameters are external **dependencies** and whose return value is a **worker**. 

If the factory returns a function, that function is called a **worker function**. If it returns an object, that object is called a **worker object**. If the factory returns anything else, then it's not a very good factory at all.

Any external dependencies required by the factory, or factory's worker, are passed to the factory upon execution, as function parameters. Any abstract dependency at this point would be resolved before the factory's execution.

Anything within the factory's execution context is said to be in the **factory's lexical scope**. Anything within a worker function's execution context is said to be within the **worker's lexical scope**. Anything within a worker object method is considered to be within the worker object's **dynamic scope**.










