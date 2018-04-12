## Layer 1: Factory / Worker

_[In-depth explanation](./layer1indepth)_

JavaScript is missing the required functionality to fully implement the class/inheritance model, yet we still talk about JavaScript in the old regime's terms, e.g. like prototypical <u>inheritance</u>. At every turn it seems ideas are borrowed from the class/inheritance model; there have been entire libraries built to impersonate class/inheritance in `JavaScript`.

> I think that the large exposure and success of the class/inheritance model has biased the community; if all we know is class/inheritance, then everything looks like a class and we talk in terms of types.

From the class/inheritance model we've learned to think about programming by grouping data and functionality into classes; a class has fields and properties which represent data, along with functions and methods that perform class specific functionality. 

On the other hand, we have ideas like domain-driven design, which would suggest we separate the data domain, so we end up creating abstract concepts, such as Dto classes, just to store data in transit.

**LAYER 1** replaces class/inheritance in two ways, generic objects and factories. The standard `JavaScript` Object is simply a collection of properties; key / value pairs. This is basically the same as an instantiated object's properties/fields. Additionally, what's left over are the object's methods/functions, aka functionality. This is where the factories come in.







