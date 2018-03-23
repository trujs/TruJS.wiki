## Introduction

TruJS is a development platform for **full stack JavaScript** applications (NodeJS and browsers). It begins with a style of writing code, replacing the popular class/inheritance model with a factory/worker pattern; something more suitable for the JavaScript language ([Layer 1](./layer1)). Then it employs dependency injection to determine the arguments for the factory function calls ([Layer 2](./layer2)). Finally, an IOC container is provided for centralizing the resolution of dependencies ([Layer 3](./layer3)).

To help facilitate the TruJS patterns and follow best practices, TruJS includes, among others, a [compiler](/trujs/TruJS.compile/wiki), a [test system](/trujs/TruJS.test/wiki), a [view system](/trujs/TruJS.simpleViewSystem/wiki), and a [routing system](/trujs/TruJS.simpleViewSystem/wiki/routing). These systems promote Test Driven Development, Dependency Injection, Inversion of Control, and implements a structured way of writing and organizing JavaScript applications.

_Checkout the [TruJS Levels Diagram](./trujs-levels-diagram) for a quick glance at how the levels stack up._

#### Compiler

The compiler uses five steps, called the _compile work-flow_, to organize compilation operations; file collection, pre-compiler, assembler, formatter, and post-compiler. A _compiler type_ implements handlers for one, more or all of those steps to create a _compile work-flow_ that performs specific tasks. 

The various built-in _compiler types_ help perform operations such as, gathering Factories and other assets, naming and assembling them into a single file, and saving the file to a directory.

It compiles both NodeJS and browser applications.

#### Test System

The test system includes mocks, function spies, object spies, conversions, and assertions. It employs a three step testing process (arrange, act and assert), wrapped in a factory function for a shared lexical scope. Dependencies can be declared and shared among the test factories.

The **test** _compile type_, by default, looks for files suffixed with `.spec.js` and uses annotations in each file to identify if the file is a test or dependency, the title or label, and whether the test is for node, browser, or both.
