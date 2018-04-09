_If you are new to TruJS, this is a great place to start. Welcome._

## Introduction

TruJS is a development platform for **full stack** _JavaScript_ applications; compatible with NodeJS and modern browsers. 

It began as an experiment to get familiar with some of the industry best practices -- such as Inversion of Control (IoC), Dependency Injection (DI), Code to Contract, and Test Driven Development (TDD) -- as well as testing a hypothesis that _JavaScript_ would be more effective if the class/inheritance model was replaced with something more suited to the language's uniqueness.

* JIT Compile
* Closures
* Prototype Chaining
* Object methods - create, keys, getPrototypeOf
* Property Descriptors - defineProperties, defineProperty
* Lexical Scoping - const, var, let
* Dynamic Scope
* Coercion

The base of the TruJS platform is comprised of three layers that define the TruJS grammar; how to build and organize TruJS applications.

1. [LAYER 1](./layer1) - Factory / Worker
2. [LAYER 2](./layer2) - Dependency Injection
3. [LAYER 3](./layer3) - IoC Container

To help facilitate the TruJS patterns and follow best practices, TruJS includes, among others, a 

* [COMPILER](/trujs/TruJS.compile/wiki) - collect, pre-compile, assemble, format, post-compile, output
* [TEST SYSTEM](/trujs/TruJS.test/wiki) - arrange, act, assert
* [VIEW SYSTEM](/trujs/TruJS.simpleViewSystem/wiki) - expression, template, view, state, controller
* [ROUTING SYSTEM](/trujs/TruJS.simpleViewSystem/wiki/routing) - app, router, middlware

These systems promote Inversion of Control (IoC), Dependency Injection (DI), Test Driven Development (TDD), and provides a structured way of writing and organizing JavaScript applications.
