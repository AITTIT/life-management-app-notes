# Intellisense and language servers

IntelliSense is not one centralized database containing information about every programming language. It is a general set of IDE features whose information comes from language-specific tooling.

## **1. Where does the information come from?**

Different languages have different ways of providing information to IntelliSense.

| Information source          | What it provides                                               |
| --------------------------- | -------------------------------------------------------------- |
| Language extensions         | Language-specific support in VS Code                           |
| Language servers            | Code completion, diagnostics, navigation, etc.                 |
| Compiler / language tooling | Syntax, types, symbols and semantic information                |
| Project files               | References, dependencies, configurations and target frameworks |
| Libraries and frameworks    | Available classes, methods, properties and documentation       |

**Visual Studio Code**

Uses C# language support, typically provided through the C# Dev Kit and C# extension, which integrate with Roslyn-based language services.

Roslyn is particularly interesting because it is not just a compiler. It exposes APIs that allow development tools to understand C# code.

## **2. What is a language server?**

This is an important concept, especially when working with VS Code.

A language server is a separate program that understands a particular programming language and communicates with the editor.

For example:

**VS Code**

Editor interface

**Language Server Protocol (LSP)**

Standardized communication protocol

**Language server**

Language-specific understanding and analysis

The editor sends requests such as:

- What methods are available at this position?
- What is the type of this variable?
- Where is this method defined?
- Does this code contain errors?

The language server analyzes the code and sends the results back.

This communication standard is called the Language Server Protocol (LSP).

It was originally developed by Microsoft and allows different editors to use the same language-support implementation.

## **3. Why does it support so many languages?**

Because the editor itself doesn't need to understand every programming language.

Instead, language-specific tools provide that understanding.

For example, VS Code can support:

| Language   | Typical language tooling                      |
| ---------- | --------------------------------------------- |
| C#         | Roslyn-based C# tooling                       |
| Python     | Pylance                                       |
| C/C++      | Microsoft C/C++ extension and language server |
| Java       | Eclipse JDT Language Server                   |
| TypeScript | TypeScript Language Service                   |
| Rust       | rust-analyzer                                 |

Some languages use LSP, while others use different communication mechanisms or built-in language services.

## **4. An interesting distinction: IntelliSense doesn't necessarily know everything**

Consider this C# code:

```
MyObject obj = new MyObject();

obj.
```

How does IntelliSense know what to suggest?

It analyzes:

1. The declared type of `obj`.
2. The definition of `MyObject`.
3. Its available public members.
4. Any referenced libraries and dependencies.

This is called **semantic analysis**: understanding what code actually means, rather than merely recognizing its text.

That's why IntelliSense can provide accurate suggestions even when your code contains thousands of classes spread across multiple projects and external libraries.

**The key takeaway:** IntelliSense is an IDE capability, not a programming-language feature. Language-specific tooling (often through language servers) supplies the information, while the IDE presents it to you in a consistent interface.