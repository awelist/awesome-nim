# Awesome Nim



[![Awesome Lists](https://srv-cdn.himpfen.io/badges/awesome-lists/awesomelists-flat.svg)](https://github.com/brandonhimpfen/awesome-lists) [![Support Open Work](https://img.shields.io/badge/Support-Open%20Work-0A0A0A?style=flat&logo=github)](https://github.com/brandonhimpfen/support) [![GitHub Sponsor](https://srv-cdn.himpfen.io/badges/github/github-flat.svg)](https://github.com/sponsors/brandonhimpfen) [![Buy Me a Coffee](https://srv-cdn.himpfen.io/badges/buymeacoffee/buymeacoffee-flat.svg)](https://buymeacoffee.com/brandonhimpfen) [![Ko-Fi](https://srv-cdn.himpfen.io/badges/kofi/kofi-flat.svg)](https://ko-fi.com/brandonhimpfen) [![X](https://srv-cdn.himpfen.io/badges/twitter/twitter-flat.svg)](https://x.com/ListsAwesome) [![Facebook](https://srv-cdn.himpfen.io/badges/facebook-pages/facebook-pages-flat.svg)](https://www.facebook.com/awesomelists) [![PayPal](https://srv-cdn.himpfen.io/badges/paypal/paypal-flat.svg)](https://www.paypal.com/donate/?hosted_button_id=3LLKRXJU44EJJ)

## Table of Contents

- [Compilers & Package Management](#compilers-package-management)
- [Web Development & Micro-Frameworks](#web-development-micro-frameworks)
- [Scientific Computing & Deep Learning](#scientific-computing-deep-learning)
- [GUI & Graphics Toolkits](#gui-graphics-toolkits)
  - [Desktop & Web GUIs](#desktop-web-guis)
  - [Game Development & Audio](#game-development-audio)
- [C/C++ Interop & Metaprogramming](#cc-interop-metaprogramming)
- [Related Awesome Lists](#related-awesome-lists)
- [Contribute](#contribute)
- [License](#license)

> A curated list of resources for the Nim programming language, web frameworks, metaprogramming toolkits, numerical computing libraries, GUI frameworks, and C/C++ interop tools.

Nim is a statically typed, compiled systems programming language combining Python-like expressiveness with performance comparable to C. Featuring a powerful macro system, zero-cost abstractions, multi-target compilation (C, C++, JavaScript), and customizable memory management (ORC/ARC), Nim powers high-performance backends, game engines, scientific tools, and embedded platforms. This list is intended for systems engineers, backend developers, game developers, and performance-critical software architects.

_Support ongoing maintenance and curation via [GitHub Sponsors](https://github.com/sponsors/brandonhimpfen)._

## Compilers & Package Management

Toolchains, compilers, build helpers, and package management utilities for managing Nim environments.

- [Nim Compiler](https://github.com/nim-lang/Nim) — Official reference compiler translating Nim source code into efficient C, C++, or JavaScript targets.
- [Nimble](https://github.com/nim-lang/nimble) — Official package manager and build system for the Nim ecosystem.
- [choosenim](https://github.com/dom96/choosenim) — Tool for installing and switching between multiple active Nim compiler releases.
- [nlvm](https://github.com/arnetheduck/nlvm) — LLVM-based backend compiler for Nim providing direct machine code generation.
- [INim](https://github.com/dimscord/inim) — Interactive REPL and command-line shell for rapid Nim prototyping.

## Web Development & Micro-Frameworks

HTTP servers, REST routing engines, full-stack frameworks, and single-page web engines built in pure Nim.

- [Jester](https://github.com/dom96/jester) — Popular Sinatra-like web framework providing an elegant DSL for HTTP routing and web applications.
- [Prologue](https://github.com/planety/prologue) — Powerful, full-stack web framework written in Nim designed for flexibility and async performance.
- [HappyX](https://github.com/Hnorm/happyx) — Macro-oriented asynchronous web framework supporting server-side routing and SPA generation.
- [Karax](https://github.com/karaxnim/karax) — Framework for developing single-page web applications using a virtual DOM rendered into JavaScript.
- [Rosencrantz](https://github.com/dashing-yokai/rosencrantz) — DSL for constructing HTTP web servers inspired by Akka HTTP routing compositions.

## Scientific Computing & Deep Learning

Tensor libraries, arbitrary-precision arithmetic, matrix engines, and numerical analysis toolkits.

- [Arraymancer](https://github.com/mratsim/Arraymancer) — Fast, ergonomic tensor library for CPU, GPU (CUDA/OpenCL), and embedded devices focused on deep learning.
- [Laser](https://github.com/numip/laser) — Highly tuned primitives for executing tensor operations and computer vision pipelines efficiently on hardware accelerators.
- [neo](https://github.com/andreaferretti/neo) — Matrix and linear algebra library for Nim leveraging BLAS and LAPACK bindings.
- [stint](https://github.com/status-im/stint) — Stack-based arbitrary-precision integer library providing portable, fast arithmetic for resource-restricted systems.

## GUI & Graphics Toolkits

Cross-platform user interfaces, 2D rendering abstractions, and game engine bindings.

### Desktop & Web GUIs

- [NiGui](https://github.com/kruptein/NiGui) — Cross-platform desktop GUI toolkit written natively in Nim.
- [nimx](https://github.com/yglukhov/nimx) — Desktop, mobile, and web GUI framework providing rich widget composition.
- [pixie](https://github.com/treeform/pixie) — Full-featured 2D vector graphics library handling fonts, rasterization, path blitting, and image manipulation.

### Game Development & Audio

- [Nico](https://github.com/impbox/nico) — 2D game development framework in Nim inspired by the PICO-8 fantasy console.
- [frag](https://github.com/frag-engine/frag) — Lightweight 3D/2D game engine built for multi-platform deployment.
- [Godot-Nim](https://github.com/prabirshrestha/godot-nim) — High-performance native bindings for embedding Nim scripts within the Godot Game Engine.

## C/C++ Interop & Metaprogramming

Automatic wrapping tools, compile-time AST transformation utilities, and binding generators.

- [nimterop](https://github.com/nim-lang/nimterop) — Package designed to automate C/C++ header parsing and generate seamless Nim bindings.
- [c2nim](https://github.com/nim-lang/c2nim) — Tool for translating ANSI C/C++ source code and header files directly into idiomatic Nim code.
- [Nimpy](https://github.com/yglukhov/nimpy) — Native bridge enabling bidirectional interoperability between Nim and Python without runtime code generation.
- [macroutils](https://github.com/NValentin/macroutils) — Helper package simplifying the creation and manipulation of Nim ASTs within macros.

## Related Awesome Lists

- [Awesome D](https://github.com/brandonhimpfen/awesome-d) — High-performance systems languages, CTFE metaprogramming, and fiber concurrency.
- [Awesome Functional Programming](https://github.com/brandonhimpfen/awesome-functional-programming) — Purely functional concepts, immutability, type systems, and lambda calculus.
- [Awesome Open Source](https://github.com/brandonhimpfen/awesome-open-source) — Guidelines, licensing models, and project governance for open software repositories.

## Contribute

Contributions are welcome. Please ensure your submission fully follows the requirements outlined in [`CONTRIBUTING.md`](CONTRIBUTING.md), including formatting, scope alignment, and category placement.

Pull requests that do not adhere to the contribution guidelines may be closed.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
