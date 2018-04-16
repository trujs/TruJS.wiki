## Introduction

TruJS is a development platform for **full stack** `JavaScript` applications, using NodeJS and modern browsers.

It began as an experiment to get more familiar with the `JavaScript` language, learn about -- Inversion of Control (IoC), Dependency Injection (DI), Code to Contract, Unit Tests and Test Driven Development (TDD) -- and to test a hypothesis that `JavaScript` would be more effective if the class-based model was completely abandoned and replaced with patterns more suited to the language's uniqueness.

_The TruJS platform requires advance knowledge of the `JavaScript` language. If you are new to, or less familiar with, the JavaScript language, may I suggest [Effective JavaScript](https://www.amazon.com/s/ref=nb_sb_noss_2?url=search-alias%3Ddigital-text&field-keywords=Effective+JavaScript) and the [You Don't Know JS](https://www.amazon.com/s/ref=nb_sb_noss?url=search-alias%3Ddigital-text&field-keywords=you+don%27t+know+js&rh=n%3A133140011%2Ck%3Ayou+don%27t+know+js) Series._

### Objectives

* Abandon and Replace Class-Based Model
* Provide Structured Development using Simplified Patterns
* Create [Micro-Module](#micro-module-environment) Environment
* Incorporate Dependency Injection and Inversion of Control
* Implement Test Driven Development

### Layers

The base of the TruJS platform is comprised of three layers that define the TruJS grammar; how to build and organize TruJS applications.

1. [LAYER 1](./layer1) - Factory / Worker
2. [LAYER 2](./layer2) - Dependency Injection
3. [LAYER 3](./layer3) - IoC Container

### Utilities

The TruJS platform includes a few utilities to help facilitate the TruJS patterns and follow best practices.

* [COMPILER](/trujs/TruJS.compile/wiki) - collect, pre-compile, assemble, format, post-compile, output
* [TEST SYSTEM](/trujs/TruJS.test/wiki) - arrange, act, assert
* [VIEW SYSTEM](/trujs/TruJS.simpleViewSystem/wiki) - view, state, controller
* [ROUTING SYSTEM](/trujs/TruJS.compile/wiki/routing) - app, router, middlware

### Micro-Module Environment

A factory, being a function, has its own internal lexical scope. The variables and functions declared inside a factory are private (unless exposed in a closure or as a property). Dependencies are resolved externally and provided to the factory upon execution, rather than being created internally by the factory.

This creates a micro environment, which contains only the code necessary to perform a specific task; whether that is using external dependencies in a specific manner or sequence, creating unique functionality, or a combination of the two. In this way you can consider a factory a unit, and separating functionality into units creates a modular environment.

A TruJS factory is a micro-module and a TruJS application is a grouping of these micro-module factories.