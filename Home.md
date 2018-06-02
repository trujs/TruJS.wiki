## Introduction

TruJS is a development platform for **full stack** `JavaScript` applications, using NodeJS and modern browser technologies. It provides methodologies and supporting functionality for creating applications using only `JavaScript`. No need to learn a different server side language, like C#, Ruby, or PHP.

The methodologies are built based on the modern `JavaScript` interpreter, making the optimization and interpretation more efficient. This approach, along with the idea of a micro-module environment, empowers developers to create performant applications with small file sizes.

It has a view system for UI development, a routing system for creating Service Oriented Architectures, a compiler to assemble projects, and a test system for various types of testing.

_The TruJS platform requires advance knowledge of the `JavaScript` language. For many years I treated `JavaScript` like a third rate language, not taking the time to actually learn it. If you are like me and could use some deep `JavaScript` knowledge, may I suggest [Effective JavaScript](https://www.amazon.com/s/ref=nb_sb_noss_2?url=search-alias%3Ddigital-text&field-keywords=Effective+JavaScript) and the [You Don't Know JS](https://www.amazon.com/s/ref=nb_sb_noss?url=search-alias%3Ddigital-text&field-keywords=you+don%27t+know+js&rh=n%3A133140011%2Ck%3Ayou+don%27t+know+js) Series._

_Personal Note_: To the many that have inspired me (directly or indirectly), taught me, or simply helped me think through things, **thank you**. Without the ideas that came before me, I would not have been able to accomplish what I have in this life. TruJS is my gift back to the open source community for all their wonderful and inspiring work. 

## Explore

* [Layers Overview](/trujs/TruJS/wiki/layers-overview)
* [Micro-Module Environment](/trujs/TruJS/wiki/Micro-Module-Environment)

## In Depth

It began as an experiment to get more familiar with the `JavaScript` language, learn about -- Inversion of Control (IoC), Dependency Injection (DI), Code to Contract, Unit Tests and Test Driven Development (TDD) -- and to test a hypothesis that `JavaScript` would be more effective if the class-based model was completely abandoned and replaced with patterns more suited to the language's uniqueness.

### Objectives

* Abandon and replace the class-based model
* Provide a structured way of developing using intuitive patterns
* Incorporate Dependency Injection and Inversion of Control
* Implement Test Driven Development
* Create a [Micro-Module](/trujs/TruJS/wiki/Micro-Module-Environment) environment

### Layers

The TruJS platform is comprised of three layers that define the TruJS grammar; how to build and organize TruJS applications.

1. [LAYER 1](./layer-1) - Factory-Worker
2. [LAYER 2](./layer-2) - Dependencies
3. [LAYER 3](./layer-3) - IoC Container

### Utilities

The TruJS platform includes a few utilities to help facilitate the TruJS patterns and follow best practices.

* [COMPILER](/trujs/TruJS.compile/wiki) - collect, pre-compile, assemble, format, post-compile, output
* [TEST SYSTEM](/trujs/TruJS.test/wiki) - arrange, act, assert
* [VIEW SYSTEM](/trujs/TruJS.simpleViewSystem/wiki) - view, state, controller
* [ROUTING SYSTEM](/trujs/TruJS.compile/wiki/routing) - app, router, middlware
* [DOCUMENT GENERATION](/trujs/TruJS.compile/wiki/Document-Generation) - _coming soon_