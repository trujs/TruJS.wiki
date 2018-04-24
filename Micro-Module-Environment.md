## Micro-Module Environment

A factory, being a function, has its own internal lexical scope. The variables and functions declared inside a factory are private. Dependencies are resolved externally and provided to the factory as arguments (rather than being created internally by the factory).

The factory contains only the code necessary to fulfill its specific purpose; whether that includes using external dependencies, defining new logic, or anything in between. A factory does not create any dependencies.

A factory is the smallest self contained **unit** in the TruJS system (classified as a dependency). It doesn't matter who is executing it as long as the appropriate external dependencies are provided; making it highly portable.

Separating functionality into smaller units create a modular environment. Small and concise factories creates a micro-module environment; requiring only the factories that are needed, not an entire framework.

![layers](https://raw.githubusercontent.com/wiki/trujs/TruJS/resources/micro-module-diagram.svg?sanitize=true)