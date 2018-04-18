## Introduction

TruJS is a development platform for **full stack** `JavaScript` applications, using NodeJS and modern browsers.

It began as an experiment to get more familiar with the `JavaScript` language, learn about -- Inversion of Control (IoC), Dependency Injection (DI), Code to Contract, Unit Tests and Test Driven Development (TDD) -- and to test a hypothesis that `JavaScript` would be more effective if the class-based model was completely abandoned and replaced with patterns more suited to the language's uniqueness.

_The TruJS platform requires advance knowledge of the `JavaScript` language. If you are like me and treated JavaScript as a 3rd rate language, may I suggest [Effective JavaScript](https://www.amazon.com/s/ref=nb_sb_noss_2?url=search-alias%3Ddigital-text&field-keywords=Effective+JavaScript) and the [You Don't Know JS](https://www.amazon.com/s/ref=nb_sb_noss?url=search-alias%3Ddigital-text&field-keywords=you+don%27t+know+js&rh=n%3A133140011%2Ck%3Ayou+don%27t+know+js) Series._

### Objectives

* Abandon and replace the Class-Based model
* Provide a structured way of developing using intuitive patterns
* Incorporate Dependency Injection and Inversion of Control
* Implement Test Driven Development
* Create a [Micro-Module](#micro-module-environment) environment

### Layers

The TruJS platform is comprised of three layers that define the TruJS grammar; how to build and organize TruJS applications.

1. [LAYER 1](./layer-1) - Factory / Worker
2. [LAYER 2](./layer-2) - Dependency Injection
3. [LAYER 3](./layer-3) - IoC Container

![layers](https://raw.githubusercontent.com/wiki/trujs/TruJS/resources/layers-diagram.svg?sanitize=true)

### Utilities

The TruJS platform includes a few utilities to help facilitate the TruJS patterns and follow best practices.

* [COMPILER](/trujs/TruJS.compile/wiki) - collect, pre-compile, assemble, format, post-compile, output
* [TEST SYSTEM](/trujs/TruJS.test/wiki) - arrange, act, assert
* [VIEW SYSTEM](/trujs/TruJS.simpleViewSystem/wiki) - view, state, controller
* [ROUTING SYSTEM](/trujs/TruJS.compile/wiki/routing) - app, router, middlware

### Micro-Module Environment

A factory, being a function, has its own internal lexical scope. The variables and functions declared inside a factory are private. Dependencies are resolved externally and provided to the factory as arguments (rather than being created internally by the factory). The factory contains only the code necessary to fulfill its specific purpose; whether that includes using external dependencies, defining new logic, or anything in between. 

A factory is the smallest self contained **unit** in the TruJS system (classified as a dependency) . It doesn't matter who is executing it as long as the appropriate external dependencies are provided; making it highly portable. It falls somewhere between a simple function and an entire NodeJS module.

Separating functionality into smaller units creates a modular environment. Small and concise factories creates a micro-modular environment. 