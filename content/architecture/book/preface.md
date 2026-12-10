---
title: "Preface"
weight: 1
---
> Dedicated to the idea that software should express the semantics of the information it manages as clearly as it 
> expresses the interfaces through which that information is edited.

# Preface

This book is not a framework manual. It is an exploration of declarative application architecture.

For more than two decades, software engineering has largely approached client-side applications from the perspective of the user interface. Frameworks have become increasingly effective at composing components, managing state and rendering complex interfaces. This evolution has enabled a remarkable generation of browser applications.

At the same time, another class of software has quietly become increasingly important.

Healthcare systems exchange standardized medical records. Financial institutions publish regulatory reports. Aviation authorities distribute navigational data. Digital libraries preserve cultural heritage. Scientific publishers exchange structured articles. Government agencies define common information models that must remain interoperable across organizations and decades.

These applications have something in common.

Their primary challenge is not rendering an interface.

Their primary challenge is preserving the meaning of information.

The information they manage exists independently of the software that edits it. It must remain understandable outside the application, interoperable with other systems and faithful to the standards that define it.

This observation leads to a simple question.

> **Should applications whose primary purpose is managing standardized information be designed differently from applications whose primary purpose is managing user interfaces?**

This book argues that they should.

Rather than presenting a new technology, the following chapters examine an architectural approach in which the model becomes the primary abstraction of an application. From that perspective emerge declarative validation, explicit dependencies, semantic interoperability and, ultimately, a different way of constructing software.

The implementation discussed throughout this book is Fore, a framework that explores these ideas in practice. The objective, however, is broader than any individual framework. The intention is to understand the architectural principles themselves—their motivations, their consequences and their applicability.

If this book succeeds, the reader should come away with a deeper understanding of declarative application architecture, regardless of whether they ultimately choose to use Fore.
