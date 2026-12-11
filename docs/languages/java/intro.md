---
slug: /languages/java/intro
title: Intro
description: Explore the Java Memory Model and Jakarta EE, essential for concurrent programming and enterprise features, to enhance your Java applications.
created: 2023-03-05
updated: 2026-12-03
---
## Installation

`brew install java`

## Java Memory Model

Java Memory Model is a set of rules all JVMs have to follow to ensure correct working of our concurrent programs.

- Out of order execution
- Field Visibility

https://www.youtube.com/watch?v=Z4hMFBvCDV4

## Jakarta EE

Jakarta EE, formerlyJava Enterprise Edition(Java EE) andJava 2 Platform, Enterprise Edition(J2EE) is a set of specifications, extending [Java SE](https://en.wikipedia.org/wiki/Java_SE) 8with specifications for enterprise features such as [distributed computing](https://en.wikipedia.org/wiki/Distributed_computing) and [web services](https://en.wikipedia.org/wiki/Web_service).Jakarta EE applications are run on [reference runtimes](https://en.wikipedia.org/w/index.php?title=Reference_runtime&action=edit&redlink=1), that can be [microservices](https://en.wikipedia.org/wiki/Microservices) or [application servers](https://en.wikipedia.org/wiki/Application_server), which handle transactions, security, scalability, [concurrency](https://en.wikipedia.org/wiki/Concurrency_(computer_science)) and management of the components it is deploying.

Jakarta EE is defined by its [specification](https://en.wikipedia.org/wiki/Program_specification). The specification defines [APIs](https://en.wikipedia.org/wiki/Application_programming_interface)(application programming interface) and their interactions. As with other [Java Community Process](https://en.wikipedia.org/wiki/Java_Community_Process) specifications, providers must meet certain conformance requirements in order to declare their products asJakarta EE compliant.

Examples of contexts in which Jakarta EE referencing runtimes are used are:[e-commerce](https://en.wikipedia.org/wiki/E-commerce), accounting, banking information systems.

https://en.wikipedia.org/wiki/Jakarta_EE

https://jakarta.ee

## Links

- [State of Java \| Datadog](https://www.datadoghq.com/state-of-java/)
- amazon corretto - a no-cost, multiplatform, production-ready distribution of the Open Java Development Kit (OpenJDK) with long-term support from Amazon. It is certified as compatible with the Java SE standard and is used internally by Amazon across thousands of production services.
