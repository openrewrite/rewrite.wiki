The Rewrite project is a mass refactoring ecosystem for Java and other source code, designed to eliminate technical debt across an engineering organization. Rewrite is designed to be plugged into various workflows, including:

* Discover and fix code as a **build tool task** (e.g. Gradle and [Maven](https://github.com/openrewrite/rewrite-maven-plugin)).
* Subsecond organization-wide **code search** for a pattern of arbitrary complexity.
* **Mass pull-request** issuance to fix a security vulnerability, eliminate the use of a deprecated API, migrate from one technology to another (e.g. JUnit asserts to AssertJ), etc.
* Mass organization-wide **Git commits** to do the same.

It builds on a custom Abstract Syntax Tree (AST) that encodes the structure and formatting of your source code. The AST is printable to reconstitute the source code, including its original formatting.

Rewrite provides high-level search and refactoring functions that can transform the AST as well as utilities for unit testing refactoring logic.