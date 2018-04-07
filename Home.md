_If you are new to TruJS, this is a great place to start. Welcome._

## Introduction

TruJS is a development platform for **full stack** _JavaScript_ applications; compatible with both NodeJS and modern browsers. 

It began as an experiment to get familiar with some of the industry best practices -- such as Inversion of Control (IoC), Dependency Injection (DI), Code to Contract, and Test Driven Development (TDD) -- as well as testing a hypothesis that _JavaScript_ would be more effective if the class/inheritance model was replaced with something more suited to the language's uniqueness.

* JIT Compile
* Closures
* Prototype Chaining
* Object methods: create, keys, etc...
* Property Descriptors 
* Lexical Scoping: const, var, let
* Dynamic Scope
* Coercion

The base of the TruJS platform is comprised of three layers that define the TruJS grammar; how to build and organize TruJS applications.

1. [LAYER 1](./layer1) - Factory / Worker
2. [LAYER 2](./layer2) - Dependency Injection
3. [LAYER 3](./layer3) - IoC Container

#### LAYER 1

JavaScript is missing the required functionality to fully implement the class/inheritance model, but is that a big deal? There are other ways of implementing encapsulation, polymorphism, and extension.

Layer 1 replaces 

#### LAYER 2

 

#### LAYER 3



### Utilities

To help facilitate the TruJS patterns and follow best practices, TruJS includes, among others, a [compiler](/trujs/TruJS.compile/wiki), a [test system](/trujs/TruJS.test/wiki), a [view system](/trujs/TruJS.simpleViewSystem/wiki), and a [routing system](/trujs/TruJS.simpleViewSystem/wiki/routing). These systems promote Test Driven Development, Dependency Injection, Inversion of Control, and implements a structured way of writing and organizing JavaScript applications.

##### Compiler

The compiler uses five steps, called the _compile work-flow_, to organize compilation operations; file collection, pre-compiler, assembler, formatter, and post-compiler. A _compiler type_ implements handlers for one, more or all of those steps to create a _compile work-flow_ that performs specific tasks. 

The various built-in _compiler types_ help perform operations such as, gathering Factories and other assets, naming and assembling them into a single file, and saving the file to a directory.

It compiles both NodeJS and browser applications.

##### Test System

The test system includes mocks, function spies, object spies, conversions, and assertions. It employs a three step testing process (arrange, act and assert), wrapped in a factory function for a shared lexical scope. Dependencies can be declared and shared among the test factories.

The **test** _compile type_, by default, looks for files suffixed with `.spec.js` and uses annotations in each file to identify if the file is a test or dependency, the title or label, and whether the test is for node, browser, or both.
