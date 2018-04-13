_If you are new to TruJS, this is a great place to start. Welcome._

_If you are new to, or less familiar with, the JavaScript language, may I suggest [Effective JavaScript](https://www.amazon.com/s/ref=nb_sb_noss_2?url=search-alias%3Ddigital-text&field-keywords=Effective+JavaScript) and the [You Don't Know JS](https://www.amazon.com/s/ref=nb_sb_noss?url=search-alias%3Ddigital-text&field-keywords=you+don%27t+know+js&rh=n%3A133140011%2Ck%3Ayou+don%27t+know+js) Series._

## Introduction

TruJS is a development platform for **full stack** `JavaScript` applications; compatible with NodeJS and modern browsers.

##### TruJS Project

A TruJS project entry point is the `manifest.json` file, which is the configuration file that the [COMPILER](/trujs/TruJS.compile/wiki) uses to build the project output. 

> This is not another `JavaScript` framework, TruJS is a `JavaScript` platform based on a simplified way of creating and organizing application components, and empowered with several utilities and libraries.

TruJS began as an experiment to get familiar with some of the current industry best practices -- Inversion of Control (IoC), Dependency Injection (DI), Code to Contract, and Test Driven Development (TDD) -- along with testing the hypothesis that `JavaScript` would be more effective if the class/inheritance model was completely replaced with patterns more suited to the language's uniqueness.

* JIT Compile
* Closure
* Promise
* Prototype Chaining
* Object Methods
* Property Descriptors
* Lexical Scoping
* Dynamic Scope
* Coercion

The base of the TruJS platform is comprised of three layers that define the TruJS grammar; how to build and organize TruJS applications.

1. [LAYER 1](./layer1) - Factory / Worker
2. [LAYER 2](./layer2) - Dependency Injection
3. [LAYER 3](./layer3) - IoC Container

The TruJS platform includes a few utilities to help facilitate the TruJS patterns and follow best practices.

* [COMPILER](/trujs/TruJS.compile/wiki) - collect, pre-compile, assemble, format, post-compile, output
* [TEST SYSTEM](/trujs/TruJS.test/wiki) - arrange, act, assert
* [VIEW SYSTEM](/trujs/TruJS.simpleViewSystem/wiki) - expression, template, view, state, controller
* [ROUTING SYSTEM](/trujs/TruJS.compile/wiki/routing) - app, router, middlware

These systems promote Inversion of Control (IoC), Dependency Injection (DI), Test Driven Development (TDD), and provide a structured way of writing and organizing JavaScript applications.
