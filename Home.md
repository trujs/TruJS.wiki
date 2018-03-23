## Introduction

TruJS is a development platform for **full stack JavaScript** applications. It begins with a style of writing code ([Layer 1](./layer1)), replacing the popular class/inheritance model with a factory/worker pattern; something more suitable for the JavaScript language. Then uses dependency injection ([Layer 2](./layer2)) to determine the arguments for the factory function calls. Finally, an IOC container is provided for centralizing the resolution of dependencies ([Layer 3](./layer3)).

To help facilitate the TruJS patterns and follow best practices, TruJS includes a [compiler](/trujs/TruJS.compile/wiki), a [test system](/trujs/TruJS.test/wiki), a [view system](/trujs/TruJS.simpleViewSystem/wiki), and a [routing system](/trujs/TruJS.simpleViewSystem/wiki/routing). These systems promote Test Driven Development, Dependency Injection, Inversion of Control, and implements a structured way of writing and organizing JavaScript applications.

_Checkout the [TruJS Levels Diagram](./trujs-levels-diagram) for a quick glance at how the levels stack up._

#### Compiler

The compiler uses five steps to organize compile operations; file collection, pre-compiler, assembler, formatter, and post-compiler. A _compiler type_ implements handlers for one, more or all of those steps.

#### Test System

The test system includes mocks, function spying, and object spying. It employs a three step testing process; arrange, act, and assert, wrapped in a factory function for a shared lexical scope.
