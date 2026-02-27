# Java Build Systems

- This directory explores how Java applications move from source code to production-ready artifacts.
- It covers building and running Java applications using tools like **Maven** and **Gradle**.
- Focus will be on build lifecycle, dependency resolution, artifact generation, and reproducibility.

## Prerequisites

- Java 17 or later
- Maven 3.9.6 or later
- Gradle 8.7 or later

## 📁 Structure

```
java/
├── maven-app/
├── gradle-app/
└── README.md
```

## Java Build Lifecycle

```
Source Code (.java)
       │
       ▼
  Compilation (javac)
       │
       ▼
  Bytecode (.class files)
       │
       ▼
  Packaging (jar / war)
       │
       ▼
  Artifact (deployable output)
```

## 🎯 Outcome

After completing this directory, you should understand:

- How Java resolves dependencies
- How build tools produce artifacts
- How to prepare Java applications for CI/CD
