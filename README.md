# Animator — Functional Language Interpreter

A browser-based animation environment powered by a custom interpreter for a subset of the Gleam programming language. Animator evaluates functional programs and translates their output into animated drawings, connecting programming language semantics with interactive visual rendering.

Developed as part of UC Berkeley's CS 61A: Structure and Interpretation of Computer Programs.

## Overview

Animator allows users to write functional programs that generate animated geometric drawings directly in the browser. The interpreter processes abstract syntax trees, evaluates expressions, manages variable environments, and produces structured drawing instructions for the rendering engine.

The project explores the underlying mechanisms of programming languages, including expression evaluation, lexical scoping, recursion, pattern matching, and higher-order functions.

## Key Features

- **Custom Interpreter:** Evaluates expressions represented as abstract syntax trees (ASTs).
- **Function Evaluation:** Supports built-in functions, user-defined functions, and recursive function calls.
- **Lexical Scoping:** Manages variable bindings and nested evaluation environments.
- **Pattern Matching:** Supports recursive list destructuring, variable binding, and conditional case expressions.
- **Lambda Expressions and Closures:** Supports anonymous functions that capture their defining environments.
- **Functional Data Structures:** Processes immutable lists and custom algebraic data types.
- **Animation Rendering:** Converts evaluated programs into time-based geometric drawing instructions.
- **Error Handling:** Provides runtime error reporting and evaluation limits.
- **Browser-Based Interface:** Enables interactive programming and animation without a dedicated backend.

## Technical Architecture

The application follows a structured interpretation pipeline:

```text
Gleam Source Code
       |
       v
Parser
       |
       v
Abstract Syntax Tree (AST)
       |
       v
Expression Evaluator
       |
       v
Runtime Values
       |
       v
Drawing Instructions
       |
       v
Browser Animation
```

The evaluator distinguishes between three fundamental representations:

| Component | Purpose |
|---|---|
| `Expr` | Represents unevaluated program expressions |
| `Value` | Represents evaluated runtime values |
| `Pattern` | Represents structures used for pattern matching and variable binding |
| Environment | Stores variable bindings and supports lexical scope |
| `Path` | Represents geometric drawing and animation instructions |

## Interpreter Implementation

My implementation focused on the core evaluation logic of the interpreter, including:

- Resolving identifiers through variable environments.
- Evaluating function calls and their arguments.
- Processing list literals and list operations.
- Implementing local variable bindings through `let` expressions.
- Evaluating conditional `case` expressions.
- Recursively matching and destructuring list patterns.
- Supporting user-defined and recursive functions.
- Implementing anonymous functions and lexical closures.

The interpreter separates expression evaluation (`eval`) from function application (`apply`), allowing complex expressions and nested function calls to be processed systematically.

## Technologies Used

| Technology | Application |
|---|---|
| Gleam | Interpreter implementation and functional programming |
| Lustre | Reactive browser-based user interface |
| JavaScript | Browser execution target |
| HTML/CSS | Application interface and styling |
| Git | Version control |

## Getting Started

### Prerequisites

- Gleam
- A modern web browser
- Git

### Installation

Clone the repository and navigate to the project directory.

Install the project dependencies:

```bash
gleam deps download
```

Run the test suite:

```bash
gleam test
```

## Concepts Explored

- Programming language design
- Abstract syntax trees
- Interpreter architecture
- Functional programming
- Recursive algorithms
- Lexical scoping and closures
- Higher-order functions
- Algebraic data types
- Immutable data structures
- Pattern matching
- Runtime error handling
- Software testing

## What I Learned

Building the evaluator strengthened my understanding of how programming languages execute code beyond their surface-level syntax. Implementing recursive evaluation, environment management, and closures provided practical experience with the abstractions underlying modern programming languages.

The project also reinforced the importance of modular software design, type safety, and systematic testing when developing interconnected software components.

## Acknowledgments

Developed as part of UC Berkeley's CS 61A coursework. The original project framework and starter code were provided by the CS 61A course staff. My contributions focused on implementing the interpreter's core evaluation functionality.
