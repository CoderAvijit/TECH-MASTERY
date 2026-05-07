# The Definitive Guide to Object-Oriented Programming in Java
### Java 7 → Java 21 | JVM Internals | Enterprise Design | Interview Mastery

---

## TABLE OF CONTENTS

- [PART 1 – JAVA FUNDAMENTALS](#part-1--java-fundamentals)
  - [1.1 JVM, JDK, JRE – Internal Architecture](#11-jvm-jdk-jre--internal-architecture)
  - [1.2 How Java Compiles and Runs: `.java` → `.class` → Execution](#12-how-java-compiles-and-runs-java--class--execution)
  - [1.3 Data Types, Variables, and Operators](#13-data-types-variables-and-operators)
  - [1.4 Control Flow](#14-control-flow)
  - [1.5 Arrays and Strings](#15-arrays-and-strings)
  - [1.6 Methods – All Types and Behaviors](#16-methods--all-types-and-behaviors)
  - [1.7 Memory Model – Stack vs Heap](#17-memory-model--stack-vs-heap)
  - [1.8 Garbage Collection Basics](#18-garbage-collection-basics)
- [PART 2 – CORE OOP CONCEPTS](#part-2--core-oop-concepts)
  - [2.1 Classes and Objects – Deep Dive](#21-classes-and-objects--deep-dive)
  - [2.2 Constructors – All Types, Chaining, Best Practices](#22-constructors--all-types-chaining-best-practices)
  - [2.3 The `this` Keyword – All 5 Uses](#23-the-this-keyword--all-5-uses)
  - [2.4 The `static` Keyword – Variables, Methods, Blocks, Nested Classes](#24-the-static-keyword--variables-methods-blocks-nested-classes)
  - [2.5 Encapsulation – Data Hiding, Getters/Setters, Real Design](#25-encapsulation--data-hiding-getterssetters-real-design)
  - [2.6 Inheritance – All Types, Constructor Chaining, IS-A](#26-inheritance--all-types-constructor-chaining-is-a)
  - [2.7 The `super` Keyword – All Uses](#27-the-super-keyword--all-uses)
  - [2.8 Method Overriding – Rules, Covariant Return, @Override](#28-method-overriding--rules-covariant-return-override)
  - [2.9 Polymorphism – Compile-Time and Runtime](#29-polymorphism--compile-time-and-runtime)
  - [2.10 Abstraction – Abstract Classes vs Interfaces](#210-abstraction--abstract-classes-vs-interfaces)
  - [2.11 Access Modifiers – All 4 Levels](#211-access-modifiers--all-4-levels)
  - [2.12 The `final` Keyword](#212-the-final-keyword)
  - [2.13 The `instanceof` Operator – Usage and Pattern Matching](#213-the-instanceof-operator--usage-and-pattern-matching)
- [PART 3 – INTERFACES & ABSTRACTION (ADVANCED)](#part-3--interfaces--abstraction-advanced)
  - [3.1 Interface Fundamentals and Internal Mechanics](#31-interface-fundamentals-and-internal-mechanics)
  - [3.2 Default Methods (Java 8)](#32-default-methods-java-8)
  - [3.3 Static Methods in Interfaces (Java 8)](#33-static-methods-in-interfaces-java-8)
  - [3.4 Private Methods in Interfaces (Java 9)](#34-private-methods-in-interfaces-java-9)
  - [3.5 Functional Interfaces (Java 8)](#35-functional-interfaces-java-8)
  - [3.6 Marker Interfaces](#36-marker-interfaces)
  - [3.7 Interface Constants – The Constant Interface Anti-Pattern](#37-interface-constants--the-constant-interface-anti-pattern)
  - [3.8 Multiple Interface Implementation and Conflict Resolution](#38-multiple-interface-implementation-and-conflict-resolution)
  - [3.9 Sealed Interfaces (Java 17)](#39-sealed-interfaces-java-17)
  - [3.10 Abstract Class vs Interface – 20-Point Definitive Comparison](#310-abstract-class-vs-interface--20-point-definitive-comparison)
- [PART 4 – ADVANCED OOP](#part-4--advanced-oop)
  - [4.1 Inner Classes – All 4 Types with Deep Use Cases](#41-inner-classes--all-4-types-with-deep-use-cases)
  - [4.2 Anonymous Classes](#42-anonymous-classes)
  - [4.3 Lambda Expressions (Java 8) – Full Coverage](#43-lambda-expressions-java-8--full-coverage)
  - [4.4 Method References – All 4 Types](#44-method-references--all-4-types)
  - [4.5 Generics – Full Coverage](#45-generics--full-coverage)
  - [4.6 Enum – Advanced Usage as OOP Type](#46-enum--advanced-usage-as-oop-type)
  - [4.7 Records (Java 16) – Immutable Data Classes](#47-records-java-16--immutable-data-classes)
  - [4.8 Sealed Classes (Java 17) – Restricted Inheritance](#48-sealed-classes-java-17--restricted-inheritance)
  - [4.9 Pattern Matching `instanceof` (Java 16+)](#49-pattern-matching-instanceof-java-16)
  - [4.10 Text Blocks (Java 15)](#410-text-blocks-java-15)
- [PART 5 – EXCEPTION HANDLING](#part-5--exception-handling)
  - [5.1 Exception Hierarchy – Full Tree](#51-exception-hierarchy--full-tree)
  - [5.2 Checked vs Unchecked Exceptions](#52-checked-vs-unchecked-exceptions)
  - [5.3 Custom Exceptions – Best Practices](#53-custom-exceptions--best-practices)
  - [5.4 Exception Chaining](#54-exception-chaining)
  - [5.5 Try-With-Resources (Java 7)](#55-try-with-resources-java-7)
  - [5.6 Multi-Catch (Java 7)](#56-multi-catch-java-7)
  - [5.7 Enterprise Exception Design](#57-enterprise-exception-design)
- [PART 6 – COLLECTIONS FRAMEWORK & GENERICS IN DEPTH](#part-6--collections-framework--generics-in-depth)
  - [6.1 The Collection Hierarchy – Every Interface Explained](#61-the-collection-hierarchy--every-interface-explained)
  - [6.2 List Implementations — ArrayList vs LinkedList vs Vector](#62-list-implementations--arraylist-vs-linkedlist-vs-vector)
  - [6.3 Set Implementations — HashSet, LinkedHashSet, TreeSet](#63-set-implementations--hashset-linkedhashset-treeset)
  - [6.4 Map Implementations — HashMap, LinkedHashMap, TreeMap, EnumMap](#64-map-implementations--hashmap-linkedhashmap-treemap-enummap)
  - [6.5 Queue and Deque — PriorityQueue, ArrayDeque](#65-queue-and-deque--priorityqueue-arraydeque)
  - [6.6 Comparable vs Comparator — Deep Dive](#66-comparable-vs-comparator--deep-dive)
  - [6.7 Iterator Pattern and ListIterator](#67-iterator-pattern-and-listiterator)
  - [6.8 Collections Utility Class](#68-collections-utility-class)
  - [6.9 Java 9–21 Collection Factory Methods](#69-java-921-collection-factory-methods)
  - [6.10 Stream API — Full Coverage](#610-stream-api--full-coverage)
  - [6.11 Optional — Null-Safe Programming](#611-optional--null-safe-programming)
  - [6.12 Common Mistakes in Collections](#612-common-mistakes-in-collections)
  - [6.13 Java Evolution — Collections](#613-java-evolution--collections)
  - [6.14 Best Practices — Collections](#614-best-practices--collections)
  - [6.15 Interview Q&A — Collections](#615-interview-qa--collections)
- [PART 7 – JAVA 8 OOP FEATURES](#part-7--java-8-oop-features)
  - [7.1 Lambdas — Syntax, Capture Rules, and invokedynamic](#71-lambdas--syntax-capture-rules-and-invokedynamic)
  - [7.2 Functional Interfaces — The Full `java.util.function` Package](#72-functional-interfaces--the-full-javautilfunction-package)
  - [7.3 Method References — All Four Types](#73-method-references--all-four-types)
  - [7.4 Default and Static Interface Methods in OOP Context](#74-default-and-static-interface-methods-in-oop-context)
  - [7.5 Date/Time API — java.time (JSR-310)](#75-datetime-api--javatime-jsr-310)
  - [7.6 Streams as Functional OOP — Advanced Patterns](#76-streams-as-functional-oop--advanced-patterns)
  - [7.7 Common Mistakes — Java 8 Features](#77-common-mistakes--java-8-features)
  - [7.8 Java Evolution — Java 8 Features](#78-java-evolution--java-8-features)
  - [7.9 Best Practices — Java 8 OOP](#79-best-practices--java-8-oop)
  - [7.10 Interview Q&A — Java 8](#710-interview-qa--java-8)
- [PART 8 – JAVA 17 MODERN OOP FEATURES](#part-8--java-17-modern-oop-features)
  - [8.1 Text Blocks — Java 15 (JEP 378)](#81-text-blocks--java-15-jep-378)
  - [8.2 Records — Java 16 (JEP 395)](#82-records--java-16-jep-395)
  - [8.3 Sealed Classes — Java 17 (JEP 409)](#83-sealed-classes--java-17-jep-409)
  - [8.4 Pattern Matching for instanceof — Java 16 (JEP 394)](#84-pattern-matching-for-instanceof--java-16-jep-394)
  - [8.5 Switch Expressions — Java 14 (JEP 361)](#85-switch-expressions--java-14-jep-361)
  - [8.6 Local Variable Type Inference — `var` (Java 10)](#86-local-variable-type-inference--var-java-10)
  - [8.7 Private Interface Methods — Java 9 (JEP 213)](#87-private-interface-methods--java-9-jep-213)
  - [8.8 Common Mistakes — Java 9–17 Features](#88-common-mistakes--java-917-features)
  - [8.9 Java 9–17 Evolution Table](#89-java-917-evolution-table)
  - [8.10 Best Practices — Java 9–17](#810-best-practices--java-917)
  - [8.11 Interview Q&A — Java 9–17](#811-interview-qa--java-917)
- [PART 9 – JAVA 21 MODERN OOP FEATURES](#part-9--java-21-modern-oop-features)
  - [9.1 Pattern Matching for Switch — Java 21 (JEP 441)](#91-pattern-matching-for-switch--java-21-jep-441)
  - [9.2 Record Patterns — Java 21 (JEP 440)](#92-record-patterns--java-21-jep-440)
  - [9.3 Sequenced Collections — Java 21 (JEP 431)](#93-sequenced-collections--java-21-jep-431)
  - [9.4 Virtual Threads — Java 21 (JEP 444, Project Loom)](#94-virtual-threads--java-21-jep-444-project-loom)
  - [9.5 Unnamed Patterns and Variables — Java 21 (JEP 443)](#95-unnamed-patterns-and-variables--java-21-jep-443)
  - [9.6 String Templates — Java 21 Preview (JEP 430)](#96-string-templates--java-21-preview-jep-430)
  - [9.7 Key Java 21 OOP Impact Summary](#97-key-java-21-oop-impact-summary)
  - [9.8 Common Mistakes — Java 21](#98-common-mistakes--java-21)
  - [9.9 Java 18–21 Evolution Table](#99-java-1821-evolution-table)
  - [9.10 Best Practices — Java 21](#910-best-practices--java-21)
  - [9.11 Interview Q&A — Java 21](#911-interview-qa--java-21)
- [PART 10 – OOP DESIGN PRINCIPLES](#part-10--oop-design-principles)
  - [10.1 SOLID Principles — Deep Dive](#101-solid-principles--deep-dive)
  - [10.2 DRY, KISS, YAGNI](#102-dry-kiss-yagni)
  - [10.3 Composition Over Inheritance](#103-composition-over-inheritance)
  - [10.4 Dependency Injection (DI)](#104-dependency-injection-di)
  - [10.5 Immutability in OOP](#105-immutability-in-oop)
  - [10.6 Common Mistakes — Design Principles](#106-common-mistakes--design-principles)
  - [10.7 Best Practices — Design Principles](#107-best-practices--design-principles)
  - [10.8 Interview Q&A — Design Principles](#108-interview-qa--design-principles)
- [PART 11 – DESIGN PATTERNS](#part-11--design-patterns)
  - [11.1 Creational Patterns](#111-creational-patterns)
  - [11.2 Structural Patterns](#112-structural-patterns)
  - [11.3 Behavioral Patterns](#113-behavioral-patterns)
  - [11.4 Pattern Selection Guide](#114-pattern-selection-guide)
  - [11.5 Interview Q&A — Design Patterns](#115-interview-qa--design-patterns)
- [PART 12 – REAL-WORLD SYSTEM DESIGN IN OOP](#part-12--real-world-system-design-in-oop)
  - [12.1 Designing a Library Management System](#121-designing-a-library-management-system)
  - [12.2 Designing a Banking System](#122-designing-a-banking-system)
  - [12.3 UML Basics — Class Diagrams](#123-uml-basics--class-diagrams)
  - [12.4 Refactoring Bad OOP to Good OOP](#124-refactoring-bad-oop-to-good-oop)
  - [12.5 OOP Anti-Patterns](#125-oop-anti-patterns)
  - [12.6 Interview Q&A — System Design](#126-interview-qa--system-design)
- [PART 13 – ADVANCED JAVA TOPICS](#part-13--advanced-java-topics)
  - [13.1 Annotations — Deep Dive](#131-annotations--deep-dive)
  - [13.2 Reflection API](#132-reflection-api)
  - [13.3 Serialization and Deserialization](#133-serialization-and-deserialization)
  - [13.4 equals() and hashCode() — Contract Deep Dive](#134-equals-and-hashcode--contract-deep-dive)
  - [13.5 Thread Safety in OOP](#135-thread-safety-in-oop)
  - [13.6 Wrapper Classes and Autoboxing](#136-wrapper-classes-and-autoboxing)
  - [13.7 Java Module System — JPMS (Java 9)](#137-java-module-system--jpms-java-9)
  - [13.8 Common Mistakes — Advanced Topics](#138-common-mistakes--advanced-topics)
  - [13.9 Best Practices — Advanced Topics](#139-best-practices--advanced-topics)
  - [13.10 Interview Q&A — Advanced Topics](#1310-interview-qa--advanced-topics)
- [PART 14 – CONCURRENCY & MULTITHREADING](#part-14--concurrency--multithreading)
  - [14.1 Process vs Thread — Foundations](#141-process-vs-thread--foundations)
  - [14.2 Creating Threads — Thread, Runnable, Callable](#142-creating-threads--thread-runnable-callable)
  - [14.3 Thread Lifecycle — All Six States](#143-thread-lifecycle--all-six-states)
  - [14.4 Synchronization — `synchronized`, Monitors, Intrinsic Locks](#144-synchronization--synchronized-monitors-intrinsic-locks)
  - [14.5 The Java Memory Model — `volatile`, Happens-Before](#145-the-java-memory-model--volatile-happens-before)
  - [14.6 Inter-Thread Communication — `wait` / `notify` / `notifyAll`](#146-inter-thread-communication--wait--notify--notifyall)
  - [14.7 Explicit Locks — `ReentrantLock`, `ReadWriteLock`, `StampedLock`](#147-explicit-locks--reentrantlock-readwritelock-stampedlock)
  - [14.8 Atomic Classes — `java.util.concurrent.atomic`](#148-atomic-classes--javautilconcurrentatomic)
  - [14.9 Thread-Safe Collections — `ConcurrentHashMap`, `CopyOnWriteArrayList`, `BlockingQueue`](#149-thread-safe-collections--concurrenthashmap-copyonwritearraylist-blockingqueue)
  - [14.10 The Executor Framework — Thread Pools and `ExecutorService`](#1410-the-executor-framework--thread-pools-and-executorservice)
  - [14.11 `Future` and `CompletableFuture` — Async Programming](#1411-future-and-completablefuture--async-programming)
  - [14.12 Fork/Join Framework and Parallel Streams](#1412-forkjoin-framework-and-parallel-streams)
  - [14.13 Concurrency Bugs — Race, Deadlock, Livelock, Starvation](#1413-concurrency-bugs--race-deadlock-livelock-starvation)
  - [14.14 Virtual Threads — Java 21 (Project Loom)](#1414-virtual-threads--java-21-project-loom)
  - [14.15 Common Mistakes — Concurrency](#1415-common-mistakes--concurrency)
  - [14.16 Best Practices — Concurrency](#1416-best-practices--concurrency)
  - [14.17 Java Evolution — Concurrency Timeline](#1417-java-evolution--concurrency-timeline)
  - [14.18 Interview Q&A — Concurrency](#1418-interview-qa--concurrency)

---

# PART 1 – JAVA FUNDAMENTALS

> Foundation for everything. You cannot understand OOP in Java without understanding the platform it runs on.

---

## 1.1 JVM, JDK, JRE – Internal Architecture

### 📖 Definition

- **JDK (Java Development Kit):** The complete development toolkit. Includes the compiler (`javac`), debugger, profiler, documentation tools, and the JRE. You need this to *write and compile* Java.
- **JRE (Java Runtime Environment):** The runtime-only package. Includes the JVM and standard class libraries. You need this to *run* compiled Java programs. Deprecated as a standalone distribution since Java 11.
- **JVM (Java Virtual Machine):** An abstract computing machine that executes Java bytecode. It is the reason Java is platform-independent — the JVM is platform-*specific*, but the bytecode it runs is not.

---

### 💡 Why It Exists

Before Java, languages like C and C++ compiled directly to native machine code. A program compiled on Windows would not run on Linux. Java solved this with the **"Write Once, Run Anywhere"** (WORA) model:

1. You compile `.java` source to `.class` bytecode (platform-neutral).
2. A platform-specific JVM interprets or JIT-compiles that bytecode at runtime.

The separation of JDK/JRE/JVM also allows system administrators to deploy only the JRE on production servers, keeping the attack surface small.

---

### 🌍 Real-World Analogy

Think of a **recipe (source code)** written in English. You translate it into a universal cooking notation (bytecode). Now any chef (JVM) who knows that universal notation — whether in Tokyo, London, or Mumbai — can execute the recipe on their local kitchen equipment (OS + hardware). The translator who created the universal notation is the **JDK**. The chef's kitchen is the **JRE**. The chef's brain that understands the notation is the **JVM**.

---

### 🔍 Deep Technical Explanation

#### JDK Architecture (Java 11+)

```
JDK
├── javac          (Java Compiler)
├── java           (JVM Launcher)
├── javadoc        (Documentation Generator)
├── jar            (Archive Tool)
├── jlink          (Module-based JRE builder — Java 9+)
├── jshell         (REPL — Java 9+)
├── jconsole       (JVM monitoring)
├── jmap / jstack  (Heap/thread dump tools)
└── JRE
    ├── java.lang, java.util, java.io ... (Standard Libraries)
    └── JVM
        ├── Class Loader Subsystem
        ├── Runtime Data Areas
        ├── Execution Engine
        └── Native Method Interface (JNI)
```

#### JVM Internal Architecture — Detailed

```
┌──────────────────────────────────────────────────────────┐
│                         JVM                              │
│                                                          │
│  ┌─────────────────────────────────────────────────┐    │
│  │           CLASS LOADER SUBSYSTEM                │    │
│  │  Bootstrap → Extension → Application → Custom   │    │
│  └─────────────────────────────────────────────────┘    │
│                          │                               │
│                          ▼                               │
│  ┌─────────────────────────────────────────────────┐    │
│  │           RUNTIME DATA AREAS                    │    │
│  │                                                 │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │    │
│  │  │  Method  │  │   Heap   │  │ JVM Stacks   │  │    │
│  │  │   Area   │  │          │  │ (per thread) │  │    │
│  │  │(Metaspace│  │ Young Gen│  │              │  │    │
│  │  │ Java 8+) │  │ Old Gen  │  │ ┌──────────┐ │  │    │
│  │  └──────────┘  └──────────┘  │ │  Frame   │ │  │    │
│  │                               │ │ -locals  │ │  │    │
│  │  ┌──────────┐  ┌──────────┐  │ │ -operand │ │  │    │
│  │  │  PC      │  │ Native   │  │ │  stack   │ │  │    │
│  │  │ Register │  │  Method  │  │ │ -frame   │ │  │    │
│  │  │(per thrd)│  │  Stack   │  │ │  data    │ │  │    │
│  │  └──────────┘  └──────────┘  │ └──────────┘ │  │    │
│  │                               └──────────────┘  │    │
│  └─────────────────────────────────────────────────┘    │
│                          │                               │
│                          ▼                               │
│  ┌─────────────────────────────────────────────────┐    │
│  │              EXECUTION ENGINE                   │    │
│  │  ┌───────────┐  ┌─────────────────────────────┐ │    │
│  │  │Interpreter│  │   JIT Compiler              │ │    │
│  │  │           │  │  (C1 – Client, C2 – Server) │ │    │
│  │  └───────────┘  └─────────────────────────────┘ │    │
│  │  ┌────────────────────────────────────────────┐  │    │
│  │  │         Garbage Collector                  │  │    │
│  │  └────────────────────────────────────────────┘  │    │
│  └─────────────────────────────────────────────────┘    │
│                          │                               │
│  ┌─────────────────────────────────────────────────┐    │
│  │          NATIVE METHOD INTERFACE (JNI)          │    │
│  │      Bridges Java ↔ Native C/C++ libraries      │    │
│  └─────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────┘
```

#### Class Loader Subsystem — Deep Dive

The ClassLoader loads `.class` files into memory. It operates in three phases:

**1. Loading** — Reads the `.class` file binary and creates a `Class` object in the Method Area.

**2. Linking**
- **Verification:** Checks bytecode for structural correctness (no stack overflow, valid opcodes, type safety). This is what makes the JVM secure.
- **Preparation:** Allocates memory for class-level (static) variables and sets them to default values (`0`, `null`, `false`).
- **Resolution:** Replaces symbolic references (class/method names as strings) with direct memory references.

**3. Initialization** — Runs static initializer blocks and assigns static field values.

**ClassLoader Delegation Model (Parent-First):**
```
Bootstrap ClassLoader  ← loads rt.jar / java.* (written in C++)
        ↑
Extension ClassLoader  ← loads jre/lib/ext/*.jar (Java 8)
        ↑                 or named modules (Java 9+)
Application ClassLoader ← loads your classpath
        ↑
Custom ClassLoader     ← your own (frameworks like Spring use this)
```

When you ask `AppClassLoader` to load `com.example.MyClass`, it first delegates *upward* to Bootstrap. Only if Bootstrap cannot find it does responsibility flow back down. This prevents malicious code from replacing `java.lang.String`.

#### Method Area (Metaspace since Java 8)

Stores:
- Class metadata (name, superclass, interfaces, modifiers)
- Method bytecode
- Static variables
- Constant pool (string literals, numeric constants)
- `static final` constants

**Critical change:** Before Java 8, this was called **PermGen** (Permanent Generation) and had a fixed size — causing dreaded `OutOfMemoryError: PermGen space` in large apps. Java 8 replaced it with **Metaspace**, which lives in **native memory** (off-heap) and grows dynamically. This eliminated most PermGen OOM errors.

#### JVM Stack & Stack Frames

Each thread has its own JVM Stack. Each method invocation pushes a **Stack Frame** onto it. A frame contains:

```
Stack Frame for method:  int add(int a, int b)
┌────────────────────────────────────────────┐
│  Local Variable Array                      │
│  [0]=this  [1]=a  [2]=b  [3]=result        │
├────────────────────────────────────────────┤
│  Operand Stack                             │
│  (working area for bytecode instructions)  │
├────────────────────────────────────────────┤
│  Frame Data                                │
│  (reference to runtime constant pool,      │
│   exception table, return address)         │
└────────────────────────────────────────────┘
```

When the method returns, its frame is popped. `StackOverflowError` occurs when frames accumulate beyond the stack's capacity (usually deep recursion).

#### Heap

All objects live here. Shared across threads. Managed by the GC.

```
Heap (Java 8+)
├── Young Generation
│   ├── Eden Space      ← new objects born here
│   ├── Survivor S0     ← objects that survived 1 minor GC
│   └── Survivor S1     ← objects that survived 2+ minor GCs
└── Old Generation (Tenured)
    └── long-lived objects promoted from Young Gen
```

#### PC Register (Program Counter)

Each thread has a PC register that holds the address of the *currently executing bytecode instruction*. For native methods, this is undefined.

#### Execution Engine

- **Interpreter:** Reads and executes bytecode line by line. Simple but slow — each instruction is re-interpreted every time.
- **JIT Compiler:** Identifies "hot" code (frequently executed methods/loops) via profiling, compiles them to native machine code, and caches it. Future calls skip interpretation.
  - **C1 (Client Compiler):** Fast compilation, light optimization. Good for short-lived apps.
  - **C2 (Server Compiler):** Slower compilation, aggressive optimization (inlining, escape analysis, loop unrolling). Good for long-running servers.
  - **Tiered Compilation (Java 7+, default Java 8+):** Code starts with C1, then if still hot, gets C2-compiled. Best of both worlds.

---

### 🔄 Java Version Evolution

| Version | Change |
|---------|--------|
| Java 7  | Tiered Compilation introduced |
| Java 8  | PermGen → Metaspace; G1GC becomes default option |
| Java 9  | Module System (JPMS); `jlink` to build minimal JREs |
| Java 11 | JRE no longer distributed separately; `java` can run `.java` directly |
| Java 14 | ZGC and Shenandoah GC production-ready |
| Java 17 | G1GC is default; strong encapsulation of JDK internals |
| Java 21 | Virtual Threads (Project Loom) add new thread stack model |

---

### 🎯 Best Practices

1. Always use the LTS version of the JDK in production (Java 11, 17, 21).
2. Set `-Xms` (initial heap) and `-Xmx` (max heap) explicitly — never rely on defaults for production servers.
3. Use `jlink` (Java 9+) to create minimal custom JREs for containerized apps, reducing Docker image size.
4. Monitor Metaspace with `-XX:MaxMetaspaceSize` to prevent unbounded native memory growth in apps that generate lots of classes (reflection, CGLIB proxies).
5. Use `-XX:+UseG1GC` (default Java 9+) or `-XX:+UseZGC` (Java 15+) for low-latency applications.

---

### ❓ Interview Q&A

**Q1: What is the difference between JDK, JRE, and JVM?**
> JDK is the full development kit (compiler + tools + JRE). JRE is the runtime environment (JVM + standard libraries). JVM is the abstract virtual machine that executes bytecode. JDK ⊃ JRE ⊃ JVM.

**Q2: Why was PermGen replaced by Metaspace in Java 8?**
> PermGen had a fixed, configurable size in the heap, frequently causing `OutOfMemoryError: PermGen space` when applications loaded many classes (e.g., OSGi containers, large Spring applications). Metaspace resides in native memory and auto-grows, eliminating the fixed-size limitation. Developers can still cap it with `-XX:MaxMetaspaceSize`.

**Q3: What is JIT compilation and how does Tiered Compilation work?**
> JIT (Just-In-Time) compilation converts frequently-executed bytecode into native machine code at runtime. Tiered Compilation (default since Java 8) starts methods in the interpreter, then compiles them with C1 (fast, lightly optimized), and finally with C2 (slow, heavily optimized) if they remain hot. This gives fast startup AND peak throughput.

**Q4: Explain the ClassLoader delegation model and why it matters for security.**
> When loading a class, a ClassLoader first delegates to its parent. If the parent cannot find it, the child loads it. This means `java.lang.String` is always loaded by Bootstrap ClassLoader and cannot be overridden by user code — preventing malicious class substitution attacks.

**Q5: What is a Stack Frame? What causes StackOverflowError?**
> A Stack Frame is created for each method invocation and stored on the thread's JVM Stack. It holds local variables, the operand stack, and frame metadata. `StackOverflowError` occurs when recursive calls (or very deep call chains) create more frames than the thread stack can hold (typically 512KB–1MB).

---

## 1.2 How Java Compiles and Runs: `.java` → `.class` → Execution

### 📖 Definition

Java uses a **two-phase execution model**:
1. **Compile time:** `javac` compiles source code (`.java`) into platform-neutral bytecode (`.class`).
2. **Runtime:** The JVM loads, verifies, and executes the bytecode — either by interpretation or JIT compilation to native code.

---

### 💡 Why It Exists

Pure interpretation (like early Python/JavaScript) is slow — every statement is re-parsed on every run. Pure compilation to native code (like C/C++) is fast but platform-specific. Java's two-phase model balances **portability** (bytecode is universal) with **performance** (JIT produces native speed for hot paths).

---

### 🌍 Real-World Analogy

Imagine an architect drawing blueprints (`.java` source). A specialized translator converts those blueprints into a standardized international building code (`.class` bytecode). A local construction crew (JVM) then reads that standardized code and builds the actual structure (execution) using their local tools and materials (OS/hardware). The same international blueprints work in any country with a trained crew.

---

### 🔍 Deep Technical Explanation

#### Phase 1: Compilation (`javac`)

```
HelloWorld.java
     │
     ▼  javac HelloWorld.java
     │
     │  javac performs:
     │  1. Lexical Analysis    → Tokenizes source code
     │  2. Syntax Analysis     → Builds Abstract Syntax Tree (AST)
     │  3. Semantic Analysis   → Type checking, name resolution
     │  4. Bytecode Generation → Emits .class file
     │
     ▼
HelloWorld.class  (contains JVM bytecode + constant pool + metadata)
```

#### What is Bytecode?

Bytecode is a compact, stack-based instruction set designed for the JVM. It is NOT assembly language and NOT native code. It is an intermediate representation.

Example: Compiling a simple addition.

Java source:
```java
int result = a + b;
```

Approximate bytecode (readable via `javap -c`):
```
iload_1      // push local variable 1 (a) onto operand stack
iload_2      // push local variable 2 (b) onto operand stack
iadd         // pop two ints, add them, push result
istore_3     // pop result, store into local variable 3 (result)
```

You can inspect bytecode yourself:
```bash
javac HelloWorld.java
javap -c HelloWorld          # shows bytecode
javap -verbose HelloWorld    # shows constant pool, flags, everything
```

#### Phase 2: Class Loading → Linking → Initialization → Execution

```
HelloWorld.class
     │
     ▼  java HelloWorld
     │
     ├─ 1. ClassLoader loads HelloWorld.class into Method Area
     │
     ├─ 2. Linking
     │     ├─ Verify: Is bytecode structurally valid?
     │     ├─ Prepare: Allocate memory for static vars (set to defaults)
     │     └─ Resolve: Replace symbolic refs with direct refs
     │
     ├─ 3. Initialize: Run static blocks, assign static field values
     │
     └─ 4. Execute: JVM calls main(String[] args)
               │
               ├─ Interpreter starts executing bytecode
               │
               └─ JIT: Hot methods compiled to native code
                        and stored in Code Cache
```

#### The `.class` File Structure

A `.class` file is a binary format defined by the JVM Specification:

```
ClassFile {
    u4    magic;                 // 0xCAFEBABE (always)
    u2    minor_version;
    u2    major_version;         // Java 17 = 61, Java 21 = 65
    u2    constant_pool_count;
    cp_info constant_pool[];     // strings, class names, method sigs
    u2    access_flags;          // public, final, abstract, etc.
    u2    this_class;
    u2    super_class;
    u2    interfaces_count;
    u2    interfaces[];
    u2    fields_count;
    field_info fields[];
    u2    methods_count;
    method_info methods[];
    u2    attributes_count;
    attribute_info attributes[]; // SourceFile, LineNumberTable, etc.
}
```

The magic number `0xCAFEBABE` is literally the first 4 bytes of every `.class` file — a deliberate Easter egg from James Gosling, co-creator of Java.

#### Complete Working Example

```java
// File: ExecutionDemo.java

/**
 * Demonstrates the full Java compilation and execution pipeline.
 * Compile: javac ExecutionDemo.java
 * Run:     java ExecutionDemo
 * Inspect: javap -c ExecutionDemo
 */
public class ExecutionDemo {

    // Static variable: stored in Method Area (Metaspace)
    // Initialized during class initialization phase
    static int classLevelCounter = 0;

    // Static initializer block: runs once during class initialization
    static {
        classLevelCounter = 10;
        System.out.println("Static init block: classLevelCounter = " + classLevelCounter);
    }

    // Instance variable: stored on the Heap, inside the object
    int instanceValue;

    // Constructor: called when 'new ExecutionDemo()' allocates object on Heap
    public ExecutionDemo(int value) {
        this.instanceValue = value; // 'this' = reference on Stack pointing to Heap object
    }

    // Instance method: bytecode stored in Method Area
    // When called, a new Stack Frame is pushed onto the calling thread's JVM Stack
    public int add(int a, int b) {
        // local variables a, b, result live in this Stack Frame's local variable array
        int result = a + b;
        return result; // frame is popped after this; result goes into caller's operand stack
    }

    // main: the JVM entry point — always this exact signature
    public static void main(String[] args) {

        // 'new ExecutionDemo(42)' allocates object on Heap
        // 'demo' is a reference variable on the Stack pointing to that Heap object
        ExecutionDemo demo = new ExecutionDemo(42);

        // method call pushes a new Stack Frame
        int sum = demo.add(3, 7);

        System.out.println("Sum: " + sum);                  // 10
        System.out.println("Instance: " + demo.instanceValue); // 42
        System.out.println("Static: " + classLevelCounter);    // 10
    }
}
```

**Output:**
```
Static init block: classLevelCounter = 10
Sum: 10
Instance: 42
Static: 10
```

---

### ⚠️ Common Mistakes

1. **Confusing compilation errors with runtime errors.** `javac` catches syntax and type errors. `java` catches `NullPointerException`, `ClassCastException`, etc. They are different phases.
2. **Forgetting `public static void main(String[] args)` exactly.** `static` is mandatory (JVM calls it without an instance). `String[] args` is mandatory even if unused.
3. **Assuming bytecode is human-readable.** It is binary. Use `javap -c` to disassemble it.
4. **Running `java HelloWorld.class` instead of `java HelloWorld`.** Pass the class name, not the filename.
5. **Ignoring `major_version` mismatch errors.** A `.class` compiled with Java 17 (major version 61) cannot run on a Java 11 JVM (understands up to version 55). The error is `UnsupportedClassVersionError`.

---

### 🔄 Java Version Evolution

| Version | Change |
|---------|--------|
| Java 7  | `invokedynamic` bytecode instruction added (foundation for lambdas) |
| Java 8  | Lambda expressions compiled using `invokedynamic` + `LambdaMetafactory` |
| Java 9  | Module system changes class loading; multi-release JARs |
| Java 11 | `java HelloWorld.java` runs single-file programs without explicit `javac` |
| Java 16 | `javac --release` flag enforces source/target version compatibility |
| Java 21 | Class-Data Sharing (CDS) archives improve startup time significantly |

---

### 🎯 Best Practices

1. Always compile with `--release N` (e.g., `javac --release 17`) to ensure source, target, and API compatibility simultaneously.
2. Use `javap -verbose ClassName` to debug subtle class loading or version issues.
3. In build tools (Maven/Gradle), always set `source` and `target` (or `release`) to prevent accidental Java version mismatches.
4. Understand that `static` blocks run at class *initialization* time — avoid heavy logic or I/O there.

---

### ❓ Interview Q&A

**Q1: What happens between writing `java HelloWorld` and seeing output on screen?**
> The JVM launcher starts, the ClassLoader loads `HelloWorld.class` from the classpath into the Method Area, performs linking (verify → prepare → resolve), runs static initializers, then calls `main(String[] args)`. The interpreter begins executing bytecode; the JIT compiler identifies and natively compiles hot methods. When `System.out.println` is called, it ultimately makes a native OS call to write to stdout.

**Q2: What is `invokedynamic` and why was it added?**
> `invokedynamic` (Java 7) allows the JVM to defer method dispatch decisions to runtime via a "bootstrap method". Before it, the JVM had only `invokevirtual`, `invokeinterface`, `invokespecial`, `invokestatic` — all with fixed dispatch semantics. Java 8 uses `invokedynamic` + `LambdaMetafactory` to implement lambda expressions efficiently without generating anonymous inner classes.

**Q3: What is `UnsupportedClassVersionError`?**
> Thrown when you try to run a `.class` file compiled for a newer JVM version on an older JVM. E.g., a class compiled with Java 17 (major version 61) on a Java 11 JVM (max supported: 55). Fix: recompile with the target JVM version, or upgrade the runtime JVM.

---

## 1.3 Data Types, Variables, and Operators

### 📖 Definition

A **data type** defines what kind of value a variable can hold and what operations can be performed on it. Java is a **statically typed** language — every variable's type is known at compile time. Variables are named storage locations in memory. Operators are symbols that perform computations on operands.

---

### 💡 Why It Exists

Without data types, the CPU would not know how many bytes to allocate or how to interpret bits in memory. The number `65` stored as a byte means the integer 65; stored as a `char` it means 'A'. Types give meaning to raw bits.

Static typing catches entire categories of bugs at compile time — passing a `String` where an `int` is expected is a compile error, not a runtime crash in production.

---

### 🌍 Real-World Analogy

Data types are like different kinds of containers in a warehouse. A box labeled "integers only" (`int`) holds whole numbers. A container labeled "text" (`String`) holds characters. A specialized flask (`double`) holds decimal measurements. You cannot put liquid in a box designed for solid blocks — the type system enforces correct usage.

---

### 🔍 Deep Technical Explanation

#### Primitive Data Types

Java has exactly **8 primitive types**. They are NOT objects — they live on the **Stack** (or embedded in objects on the Heap) for efficiency.

| Type    | Size    | Default | Range / Notes                              | Wrapper Class |
|---------|---------|---------|---------------------------------------------|---------------|
| `byte`  | 1 byte  | 0       | -128 to 127                                | `Byte`        |
| `short` | 2 bytes | 0       | -32,768 to 32,767                           | `Short`       |
| `int`   | 4 bytes | 0       | -2³¹ to 2³¹-1 (~2.1 billion)              | `Integer`     |
| `long`  | 8 bytes | 0L      | -2⁶³ to 2⁶³-1                             | `Long`        |
| `float` | 4 bytes | 0.0f    | ~±3.4×10³⁸, 6-7 decimal digits precision   | `Float`       |
| `double`| 8 bytes | 0.0d    | ~±1.8×10³⁰⁸, 15-16 decimal digits precision| `Double`      |
| `char`  | 2 bytes | '\u0000'| 0 to 65,535 (Unicode UTF-16 code unit)     | `Character`   |
| `boolean`| JVM-specific | false | true / false only                   | `Boolean`     |

**Critical note on `boolean`:** The JVM spec does not define a size for `boolean` — it is implementation-dependent. In practice, HotSpot JVM uses 1 byte for a `boolean` field in an object and 4 bytes for a local `boolean` variable (for alignment).

**Critical note on `float`/`double`:** These follow IEEE 754 standard. They cannot represent most decimal fractions exactly. `0.1 + 0.2 != 0.3` in floating-point arithmetic. **Never use `float`/`double` for monetary calculations** — use `BigDecimal`.

#### Memory Layout — Primitives vs Objects

```
Stack (method executing: void demo())
┌─────────────────────────────────┐
│  int a = 5          [a: 5    ]  │  ← value stored directly
│  double d = 3.14    [d: 3.14 ]  │  ← value stored directly
│  String s = "hi"    [s: ref  ]──┼──→  Heap: String object "hi"
│  MyObj obj = new... [obj:ref ]──┼──→  Heap: MyObj instance
└─────────────────────────────────┘
```

Primitives hold their value directly. Reference types hold a memory address pointing to the heap object.

#### Variable Types

```java
public class VariableTypes {

    // 1. CLASS VARIABLE (Static Field)
    // Stored in Method Area (Metaspace). One copy per class, shared by all instances.
    // Initialized when class loads.
    static int instanceCount = 0;

    // 2. INSTANCE VARIABLE (Field)
    // Stored on the Heap inside each object.
    // Automatically initialized to default values (0, null, false).
    int id;
    String name;        // default: null
    boolean active;     // default: false

    // 3. LOCAL VARIABLE
    // Stored in the Stack Frame of the method.
    // NOT automatically initialized — compiler forces explicit assignment before use.
    public void demonstrate() {
        int localVar;
        // System.out.println(localVar); // COMPILE ERROR: variable localVar might not have been initialized
        localVar = 42;
        System.out.println(localVar); // fine now
    }

    // 4. PARAMETER VARIABLE
    // Passed into a method — effectively a local variable initialized by the caller.
    public void process(int parameter) {
        // 'parameter' is a copy of the caller's value for primitives
        // 'parameter' is a copy of the reference for objects
        parameter = 999; // does NOT affect caller's variable (primitive pass-by-value)
    }
}
```

#### Literals and Type Suffixes

```java
int decimal  = 255;
int hex      = 0xFF;       // hexadecimal
int octal    = 0377;       // octal (rare, avoid in modern code)
int binary   = 0b11111111; // binary (Java 7+)
long big     = 9_876_543_210L;  // L suffix required; _ separator (Java 7+)
float f      = 3.14f;      // f suffix required; without it, it's a double
double d     = 3.14;       // default for decimal literals
double sci   = 1.5e-3;     // scientific: 0.0015
char letter  = 'A';
char unicode = 'A';   // also 'A'
boolean flag = true;
String text  = "Hello";    // NOT a primitive; String is a class
```

#### Type Casting

```java
// WIDENING (implicit) — no data loss, compiler handles it
int i = 100;
long l = i;        // int → long: safe, automatic
double d = l;      // long → double: safe, automatic

// NARROWING (explicit cast required) — potential data loss
double pi = 3.14159;
int truncated = (int) pi;  // truncated = 3; fractional part lost
byte b = (byte) 200;       // 200 exceeds byte max (127); result: -56 (overflow)

// OBJECT CASTING
Object obj = "Hello";       // String IS-A Object — widening (upcasting)
String s = (String) obj;    // explicit downcast — safe here
// String bad = (String) new Integer(5); // ClassCastException at runtime!
```

#### Operators — Complete Reference

```java
public class OperatorsDemo {
    public static void main(String[] args) {

        // ─── ARITHMETIC ───────────────────────────────────────────────
        int a = 17, b = 5;
        System.out.println(a + b);   // 22  — addition
        System.out.println(a - b);   // 12  — subtraction
        System.out.println(a * b);   // 85  — multiplication
        System.out.println(a / b);   // 3   — INTEGER division (truncates)
        System.out.println(a % b);   // 2   — modulo (remainder)

        // Tricky: integer division
        System.out.println(17 / 5);    // 3 (not 3.4!)
        System.out.println(17.0 / 5);  // 3.4 (at least one double → double division)
        System.out.println((double) 17 / 5); // 3.4 — explicit cast before division

        // ─── ASSIGNMENT ───────────────────────────────────────────────
        int x = 10;
        x += 5;   // x = x + 5 = 15
        x -= 3;   // x = x - 3 = 12
        x *= 2;   // x = x * 2 = 24
        x /= 4;   // x = x / 4 = 6
        x %= 4;   // x = x % 4 = 2

        // ─── INCREMENT / DECREMENT ────────────────────────────────────
        int n = 5;
        System.out.println(n++); // 5  — post-increment: use THEN increment
        System.out.println(n);   // 6
        System.out.println(++n); // 7  — pre-increment: increment THEN use
        System.out.println(n--); // 7  — post-decrement: use THEN decrement
        System.out.println(n);   // 6

        // ─── COMPARISON ───────────────────────────────────────────────
        System.out.println(5 == 5);  // true
        System.out.println(5 != 3);  // true
        System.out.println(5 > 3);   // true
        System.out.println(5 < 3);   // false
        System.out.println(5 >= 5);  // true
        System.out.println(5 <= 4);  // false

        // WARNING: == on objects compares REFERENCES, not content!
        String s1 = new String("hello");
        String s2 = new String("hello");
        System.out.println(s1 == s2);      // false (different heap objects)
        System.out.println(s1.equals(s2)); // true  (same content)

        // ─── LOGICAL ──────────────────────────────────────────────────
        boolean t = true, f = false;
        System.out.println(t && f);  // false — AND (short-circuits: if left is false, skip right)
        System.out.println(t || f);  // true  — OR  (short-circuits: if left is true, skip right)
        System.out.println(!t);      // false — NOT
        System.out.println(t & f);   // false — AND (no short-circuit, evaluates both)
        System.out.println(t | f);   // true  — OR  (no short-circuit, evaluates both)
        System.out.println(t ^ f);   // true  — XOR (exclusive OR)

        // Short-circuit example — prevents NullPointerException:
        String str = null;
        if (str != null && str.length() > 0) { // safe: if str==null, right side NOT evaluated
            System.out.println("Has content");
        }

        // ─── BITWISE ──────────────────────────────────────────────────
        int bits1 = 0b1010;  // 10
        int bits2 = 0b1100;  // 12
        System.out.println(bits1 & bits2);   // 0b1000 = 8  — AND
        System.out.println(bits1 | bits2);   // 0b1110 = 14 — OR
        System.out.println(bits1 ^ bits2);   // 0b0110 = 6  — XOR
        System.out.println(~bits1);          // -11          — NOT (bitwise complement)
        System.out.println(bits1 << 1);      // 20           — left shift (multiply by 2)
        System.out.println(bits1 >> 1);      // 5            — signed right shift (divide by 2)
        System.out.println(-10 >>> 1);       // fills with 0 — unsigned right shift

        // ─── TERNARY ──────────────────────────────────────────────────
        int score = 75;
        String grade = (score >= 60) ? "Pass" : "Fail"; // condition ? valueIfTrue : valueIfFalse
        System.out.println(grade); // Pass

        // ─── INSTANCEOF ───────────────────────────────────────────────
        Object obj = "Hello";
        System.out.println(obj instanceof String);  // true
        System.out.println(obj instanceof Integer); // false

        // Java 16+ pattern matching instanceof (covered in Part 4)
        if (obj instanceof String s3) {   // tests AND binds in one step
            System.out.println(s3.toUpperCase()); // HELLO
        }
    }
}
```

#### Operator Precedence (High → Low)

| Precedence | Operators |
|-----------|-----------|
| 1 (highest) | `()` `[]` `.` |
| 2 | `++` `--` (postfix) |
| 3 | `++` `--` `+` `-` `~` `!` (prefix/unary) |
| 4 | `*` `/` `%` |
| 5 | `+` `-` |
| 6 | `<<` `>>` `>>>` |
| 7 | `<` `>` `<=` `>=` `instanceof` |
| 8 | `==` `!=` |
| 9 | `&` |
| 10 | `^` |
| 11 | `\|` |
| 12 | `&&` |
| 13 | `\|\|` |
| 14 | `?:` (ternary) |
| 15 (lowest) | `=` `+=` `-=` etc. |

**Rule:** When in doubt, use parentheses. `(a + b) * c` is always clearer than relying on precedence.

---

### ⚠️ Common Mistakes

1. **Integer overflow silently wraps:** `int max = Integer.MAX_VALUE; max + 1` gives `-2147483648` with no exception. Use `Math.addExact()` or `long` if overflow is possible.
2. **Floating-point equality:** Never write `if (0.1 + 0.2 == 0.3)` — it evaluates to `false`. Use `Math.abs(a - b) < 1e-9` or `BigDecimal`.
3. **`==` on String/Integer:** `Integer a = 127; Integer b = 127; a == b` is `true` (Integer cache). `Integer a = 200; Integer b = 200; a == b` is `false`. Always use `.equals()` for objects.
4. **Narrowing cast data loss:** `(byte) 200` silently produces `-56`. Always validate range before narrowing.
5. **Uninitialized local variables:** Unlike fields, local variables have no default. The compiler rejects usage before assignment.
6. **`char` arithmetic:** `char c = 'A'; c + 1` produces an `int` (66), not a `char`. Use `(char)('A' + 1)` to get `'B'`.

---

### 🔄 Java Version Evolution

| Version | Change |
|---------|--------|
| Java 7  | Binary literals (`0b`), numeric literal underscores (`1_000_000`) |
| Java 8  | No primitive changes, but `Integer.sum()`, `Integer.max()` etc. added |
| Java 10 | `var` keyword infers local variable types |
| Java 16 | Pattern matching for `instanceof` (finalized) |
| Java 21 | No new primitive types; Project Valhalla (value types) in preview |

---

### 🎯 Best Practices

1. Use `int` as your default integer type. Use `long` only when values may exceed ~2 billion.
2. Use `double` for general floating-point. Never `float` unless memory-constrained (graphics buffers).
3. Use `BigDecimal` for money. `new BigDecimal("19.99")` — pass `String`, not `double`.
4. Prefer `var` (Java 10+) for local variables when the type is obvious from the right-hand side.
5. Use `Integer.MAX_VALUE` / `Integer.MIN_VALUE` constants rather than magic numbers.
6. Enable `-Xlint:all` compiler flag to catch dubious casts and overflow-prone operations.

---

### ❓ Interview Q&A

**Q1: What is the difference between `==` and `.equals()` for Strings?**
> `==` compares object references (memory addresses). `.equals()` compares character content. `new String("a") == new String("a")` is `false` because they are different heap objects. String literals may share the same object from the String Pool (`"a" == "a"` can be `true`), but this is an implementation detail you should never rely on.

**Q2: Why should you never use `float`/`double` for monetary calculations?**
> `float` and `double` use binary (base-2) floating-point, which cannot exactly represent most decimal fractions. `0.1` in binary is a repeating fraction, just as `1/3` in decimal is `0.333...`. Accumulated rounding errors can cause wrong results (e.g., `1.03 - .42` might give `0.6100000000000001`). Use `BigDecimal` with `String` constructor.

**Q3: What is integer overflow in Java and how do you detect it safely?**
> Java integer arithmetic silently wraps around on overflow (`Integer.MAX_VALUE + 1 == Integer.MIN_VALUE`). Use `Math.addExact(a, b)` (Java 8+) which throws `ArithmeticException` on overflow, or use `long` arithmetic, or check `a > Integer.MAX_VALUE - b` before adding.

---

## 1.4 Control Flow

### 📖 Definition

Control flow statements determine the *order* in which statements execute. Without them, programs would always execute top-to-bottom with no decisions, no repetition, and no early exits.

---

### 🔍 Deep Technical Explanation

#### `if` / `else if` / `else`

```java
public class ControlFlowDemo {

    // ─── IF / ELSE IF / ELSE ─────────────────────────────────────────
    public static String classify(int score) {
        if (score >= 90) {           // condition must be boolean expression
            return "A";
        } else if (score >= 80) {    // checked only if first condition was false
            return "B";
        } else if (score >= 70) {
            return "C";
        } else {                     // catch-all: all above conditions were false
            return "F";
        }
    }

    // ─── SWITCH STATEMENT (Classic) ──────────────────────────────────
    // Works with: byte, short, int, char, String (Java 7+), enum
    // Does NOT work with: long, float, double, boolean
    public static String getDayType(String day) {
        switch (day) {                // evaluated once; jumps to matching case
            case "Monday":            // fall-through begins here
            case "Tuesday":
            case "Wednesday":
            case "Thursday":
            case "Friday":
                return "Weekday";     // no fall-through because of return
            case "Saturday":
            case "Sunday":
                return "Weekend";
            default:                  // if no case matches
                return "Unknown";
        }
    }

    // ─── SWITCH EXPRESSION (Java 14+, finalized) ─────────────────────
    // Arrow syntax: no fall-through, no break needed, can return value
    public static String getDayTypeModern(String day) {
        return switch (day) {
            case "Monday", "Tuesday", "Wednesday", "Thursday", "Friday" -> "Weekday"; // multiple labels
            case "Saturday", "Sunday" -> "Weekend";
            default -> "Unknown";
        };
    }

    // ─── WHILE LOOP ──────────────────────────────────────────────────
    // Use when: number of iterations is unknown, depends on a condition
    public static int sumUntil(int limit) {
        int sum = 0;       // accumulator
        int i = 1;         // counter (must init before loop)
        while (i <= limit) {        // condition checked BEFORE each iteration
            sum += i;               // body executes if condition is true
            i++;                    // update counter — CRITICAL: forgetting this causes infinite loop
        }
        return sum;
    }

    // ─── DO-WHILE LOOP ───────────────────────────────────────────────
    // Use when: body must execute AT LEAST ONCE before condition is checked
    public static int getPositiveInput() {
        int input;
        do {
            input = (int) (Math.random() * 10 - 5); // simulating user input
            System.out.println("Got: " + input);
        } while (input <= 0); // condition checked AFTER body executes
        return input;
    }

    // ─── FOR LOOP ────────────────────────────────────────────────────
    // Use when: number of iterations is known, counter-controlled
    public static void printSquares(int n) {
        // init; condition; update — all in one line, all optional
        for (int i = 1; i <= n; i++) {
            System.out.println(i + "² = " + (i * i));
        }
        // 'i' is NOT accessible here — scoped to the for block
    }

    // ─── ENHANCED FOR (FOR-EACH) ─────────────────────────────────────
    // Use for: arrays and Iterable collections; read-only traversal
    public static int sumArray(int[] numbers) {
        int sum = 0;
        for (int num : numbers) {  // JVM internally uses array index or Iterator
            sum += num;
        }
        return sum;
    }

    // ─── BREAK AND CONTINUE ──────────────────────────────────────────
    public static void breakContinueDemo() {
        // break: exits the innermost enclosing loop immediately
        for (int i = 0; i < 10; i++) {
            if (i == 5) break;          // loop exits when i == 5
            System.out.print(i + " "); // prints 0 1 2 3 4
        }
        System.out.println();

        // continue: skips rest of current iteration, goes to next
        for (int i = 0; i < 10; i++) {
            if (i % 2 == 0) continue;  // skips even numbers
            System.out.print(i + " "); // prints 1 3 5 7 9
        }
        System.out.println();

        // LABELED BREAK — breaks out of an outer loop
        outer:                           // label for outer loop
        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++) {
                if (i == 1 && j == 1) break outer; // exits BOTH loops
                System.out.println(i + "," + j);
            }
        }
        // Output: 0,0  0,1  0,2  1,0  (stops at 1,1)
    }

    public static void main(String[] args) {
        System.out.println(classify(85));         // B
        System.out.println(getDayType("Monday")); // Weekday
        System.out.println(getDayTypeModern("Saturday")); // Weekend
        System.out.println(sumUntil(5));           // 15
        printSquares(4);
        System.out.println(sumArray(new int[]{1, 2, 3, 4, 5})); // 15
        breakContinueDemo();
    }
}
```

#### Switch Expression with `yield` (Java 14+)

```java
// When the case body needs multiple statements, use yield to return the value
int numLetters = switch (day) {
    case "Monday", "Friday", "Sunday" -> 6;
    case "Tuesday" -> 7;
    case "Thursday", "Saturday" -> 8;
    case "Wednesday" -> {
        System.out.println("Longest day name");
        yield 9;  // 'yield' returns a value from a block in switch expression
    }
    default -> throw new IllegalArgumentException("Unknown day: " + day);
};
```

---

### ⚠️ Common Mistakes

1. **Fall-through in switch:** Forgetting `break` causes execution to flow into the next case. Often a bug; occasionally intentional — always comment `// fall-through` when intentional.
2. **`=` instead of `==` in conditions:** In Java, `if (x = 5)` is a compile error (boolean expected, int assigned). Unlike C, the compiler saves you here.
3. **Infinite while loop:** Forgetting to update the loop variable (`i++`). Use a counter or ensure the condition can eventually become false.
4. **Modifying a collection during for-each:** Throws `ConcurrentModificationException`. Use an explicit `Iterator` with `iterator.remove()` instead.
5. **Switch on `null`:** Passing `null` to a `switch` statement throws `NullPointerException`. Guard with `if (value != null)` first.

---

### 🔄 Java Version Evolution

| Version | Change |
|---------|--------|
| Java 7  | `String` in `switch` statements |
| Java 14 | Switch expressions (finalized) with `->` syntax and `yield` |
| Java 17 | Pattern matching in switch (preview) |
| Java 21 | Pattern matching for switch (finalized) — covered in Part 9 |

---

### 🎯 Best Practices

1. Prefer switch expressions (Java 14+) over switch statements — they are exhaustive by default and eliminate fall-through bugs.
2. Keep loop bodies short. Extract complex logic into named methods.
3. Avoid labeled breaks — they indicate code that should be refactored into a separate method with a plain `return`.
4. For for-each vs indexed for: use for-each when you don't need the index. Use indexed for when index manipulation matters.

---

## 1.5 Arrays and Strings

### 📖 Definition

An **array** is a fixed-size, ordered collection of elements of the same type, stored contiguously in heap memory. A **String** is an immutable sequence of Unicode characters, implemented as an object backed by a `char[]` (Java 8 and earlier) or `byte[]` (Java 9+ with Compact Strings).

---

### 🔍 Deep Technical Explanation

#### Arrays — Memory Layout

```
int[] arr = {10, 20, 30, 40, 50};

Stack           Heap
┌─────────┐    ┌──────────────────────────────────────────────┐
│ arr: ref├───→│ Array Object                                  │
└─────────┘    │ ┌──────┬──────┬──────┬──────┬──────┐        │
               │ │  10  │  20  │  30  │  40  │  50  │        │
               │ └──────┴──────┴──────┴──────┴──────┘        │
               │   [0]    [1]    [2]    [3]    [4]            │
               │                                              │
               │  .length = 5 (stored in array header)        │
               └──────────────────────────────────────────────┘
```

```java
public class ArraysDemo {

    public static void main(String[] args) {

        // ─── 1D ARRAY DECLARATION AND INITIALIZATION ─────────────────
        int[] scores = new int[5];          // allocates 5 ints, default value 0
        scores[0] = 95;                     // assign elements by index (0-based)
        scores[1] = 87;

        int[] grades = {90, 85, 78, 92, 88}; // array initializer — size inferred

        // .length is a field (not method) — final, set by JVM
        System.out.println("Length: " + grades.length); // 5

        // ArrayIndexOutOfBoundsException if index < 0 or >= length
        // grades[5] = 100; // RUNTIME ERROR

        // ─── 2D ARRAY (Array of Arrays) ───────────────────────────────
        int[][] matrix = new int[3][4]; // 3 rows, 4 columns
        matrix[0][0] = 1;

        int[][] preloaded = {
            {1, 2, 3},
            {4, 5, 6},
            {7, 8, 9}
        };

        // Jagged array: rows have different lengths
        int[][] jagged = new int[3][];
        jagged[0] = new int[]{1};           // 1 element
        jagged[1] = new int[]{2, 3};        // 2 elements
        jagged[2] = new int[]{4, 5, 6};     // 3 elements

        // ─── ARRAY TRAVERSAL ─────────────────────────────────────────
        // Enhanced for-each (read-only)
        int sum = 0;
        for (int g : grades) {
            sum += g;
        }

        // Indexed for (read/write, index-aware)
        for (int i = 0; i < grades.length; i++) {
            grades[i] *= 2; // doubles each grade
        }

        // ─── JAVA ARRAYS CLASS (java.util.Arrays) ────────────────────
        int[] arr = {5, 2, 8, 1, 9, 3};
        java.util.Arrays.sort(arr);                          // in-place sort
        System.out.println(java.util.Arrays.toString(arr));  // [1, 2, 3, 5, 8, 9]
        int idx = java.util.Arrays.binarySearch(arr, 5);     // 3 (index of 5, after sort)
        int[] copy = java.util.Arrays.copyOf(arr, 4);        // [1, 2, 3, 5]
        int[] range = java.util.Arrays.copyOfRange(arr, 1, 4); // [2, 3, 5]
        int[] filled = new int[5];
        java.util.Arrays.fill(filled, 7);                    // [7, 7, 7, 7, 7]

        boolean equal = java.util.Arrays.equals(arr, copy);  // false (different lengths)

        // ─── ARRAY TO LIST ────────────────────────────────────────────
        String[] names = {"Alice", "Bob", "Charlie"};
        java.util.List<String> nameList = java.util.Arrays.asList(names); // fixed-size list backed by array
        // nameList.add("Dave"); // UnsupportedOperationException — cannot add/remove
    }
}
```

#### Strings — Deep Dive

```java
public class StringsDeepDive {

    public static void main(String[] args) {

        // ─── STRING POOL (String Interning) ───────────────────────────
        // String literals are stored in the String Pool (part of Heap, Java 7+)
        // The JVM reuses the same object for identical literals
        String s1 = "hello";
        String s2 = "hello";
        System.out.println(s1 == s2);       // true  — same pool object
        System.out.println(s1.equals(s2));  // true  — same content

        String s3 = new String("hello");    // FORCES new heap object — AVOID this
        System.out.println(s1 == s3);       // false — different objects
        System.out.println(s1.equals(s3));  // true  — same content

        // intern() adds to pool and returns the pooled reference
        String s4 = s3.intern();
        System.out.println(s1 == s4);       // true — s4 points to pool object

        // ─── STRING IMMUTABILITY ──────────────────────────────────────
        // Once created, a String's value cannot be changed.
        // "Modifications" always create new String objects.
        String original = "Hello";
        String modified = original.concat(", World!"); // NEW object on heap
        System.out.println(original);  // "Hello" — unchanged
        System.out.println(modified);  // "Hello, World!"

        // ─── COMMON STRING METHODS ────────────────────────────────────
        String text = "  Hello, Java World!  ";

        System.out.println(text.length());           // 22 — number of chars
        System.out.println(text.trim());             // "Hello, Java World!" — removes leading/trailing whitespace
        System.out.println(text.strip());            // same as trim() but Unicode-aware (Java 11+)
        System.out.println(text.toUpperCase());      // "  HELLO, JAVA WORLD!  "
        System.out.println(text.toLowerCase());      // "  hello, java world!  "
        System.out.println(text.trim().charAt(0));   // 'H'
        System.out.println(text.trim().indexOf("Java")); // 7
        System.out.println(text.trim().contains("World")); // true
        System.out.println(text.trim().replace("Java", "Python")); // "Hello, Python World!"
        System.out.println(text.trim().substring(7));    // "Java World!"
        System.out.println(text.trim().substring(7, 11)); // "Java"
        System.out.println(text.trim().startsWith("Hello")); // true
        System.out.println(text.trim().endsWith("!"));       // true

        // split — returns String[]
        String csv = "Alice,Bob,Charlie,Dave";
        String[] parts = csv.split(",");   // ["Alice", "Bob", "Charlie", "Dave"]
        System.out.println(parts.length);  // 4

        // join — static method (Java 8+)
        String joined = String.join(" | ", "Alice", "Bob", "Charlie"); // "Alice | Bob | Charlie"
        String joinedArr = String.join(", ", parts); // "Alice, Bob, Charlie, Dave"

        // ─── STRING COMPARISON ────────────────────────────────────────
        String a = "Apple";
        String b = "apple";
        System.out.println(a.equals(b));              // false — case-sensitive
        System.out.println(a.equalsIgnoreCase(b));    // true
        System.out.println(a.compareTo(b));           // negative — 'A' (65) < 'a' (97)
        System.out.println(a.compareToIgnoreCase(b)); // 0 — equal

        // ─── STRINGBUILDER — MUTABLE STRINGS ─────────────────────────
        // String concatenation in a loop creates O(n²) objects — NEVER do this
        // ❌ BAD:
        String result = "";
        for (int i = 0; i < 5; i++) {
            result += i; // creates new String object EACH iteration
        }

        // ✅ GOOD: StringBuilder is mutable, not thread-safe (use StringBuffer if needed)
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 5; i++) {
            sb.append(i);    // modifies internal char array, no new objects
        }
        String built = sb.toString(); // "01234" — creates ONE final String

        // StringBuilder methods
        StringBuilder demo = new StringBuilder("Hello");
        demo.append(", World");        // "Hello, World"
        demo.insert(5, " Beautiful");  // "Hello Beautiful, World"
        demo.delete(5, 15);            // "Hello, World"
        demo.reverse();                // "dlroW ,olleH"
        demo.replace(0, 5, "Replaced"); // replaces chars 0-4

        // ─── STRING FORMATTING ────────────────────────────────────────
        String formatted = String.format("Name: %-10s Age: %3d Score: %.2f", "Alice", 25, 98.567);
        // "Name: Alice      Age:  25 Score: 98.57"
        // %-10s: left-aligned, 10-wide string
        // %3d:   right-aligned, 3-wide integer
        // %.2f:  float with 2 decimal places (rounds)

        // Java 15+ Text Blocks (triple-quote strings)
        String json = """
                {
                    "name": "Alice",
                    "age": 25
                }
                """; // indentation is stripped relative to closing """

        // ─── STRING INTERNALS (Java 9+ Compact Strings) ───────────────
        // Before Java 9: String backed by char[] (2 bytes per char, UTF-16)
        // Java 9+: String backed by byte[] with encoding flag
        //   - Latin-1 encoding if all chars fit in 1 byte (saves 50% memory for ASCII strings)
        //   - UTF-16 encoding for strings with non-Latin characters
        // This is transparent to the developer but dramatically reduces heap usage.

        // String.chars() — returns IntStream of char values (Java 8+)
        "Hello".chars().forEach(c -> System.out.print((char) c + " ")); // H e l l o
        System.out.println();

        // ─── USEFUL JAVA 11+ STRING METHODS ─────────────────────────
        System.out.println("  ".isBlank());      // true — only whitespace
        System.out.println("  hi  ".strip());    // "hi" — Unicode-aware trim
        System.out.println("hi".repeat(3));      // "hihihi"
        "line1\nline2\nline3".lines()
            .forEach(System.out::println);       // splits on line terminators
    }
}
```

---

### ⚠️ Common Mistakes

1. **String concatenation in loops:** `str += value` in a loop creates O(n²) String objects. Always use `StringBuilder`.
2. **`==` for String comparison:** Always use `.equals()` for content comparison.
3. **`Arrays.asList()` is fixed-size:** You cannot `add` or `remove` from it. Use `new ArrayList<>(Arrays.asList(...))` for a resizable list.
4. **Array vs ArrayList:** Arrays have fixed size. If you need a dynamically growing list of objects, use `ArrayList`. Arrays of primitives are efficient for fixed numeric data.
5. **Negative array index:** Java arrays are 0-based. Index `-1` is not valid (unlike Python).

---

### 🔄 Java Version Evolution

| Version | Change |
|---------|--------|
| Java 7  | String in switch; `String.join()` not yet available |
| Java 8  | `String.join()`, `String.chars()` |
| Java 9  | Compact Strings (byte[] backing) |
| Java 11 | `isBlank()`, `strip()`, `repeat()`, `lines()` |
| Java 12 | `indent()`, `transform()` |
| Java 15 | Text Blocks (finalized) |
| Java 21 | `String.indexOf(String, int, int)` overloads |

---

## 1.6 Methods – All Types and Behaviors

### 📖 Definition

A **method** is a named block of code that performs a specific task, optionally takes input (parameters), and optionally returns a value. Methods are the primary unit of behavior in Java OOP. Every action in Java happens inside a method.

---

### 🔍 Deep Technical Explanation

```java
public class MethodsDeepDive {

    // ─── METHOD ANATOMY ──────────────────────────────────────────────
    // accessModifier returnType methodName(parameterList) throws ExceptionList
    //     { body }

    // INSTANCE METHOD — belongs to object, has access to 'this'
    private String name;

    public String getName() {   // getter — no params, returns value
        return this.name;       // 'this' refers to the current object instance
    }

    public void setName(String name) { // setter — takes param, returns void
        this.name = name;
    }

    // STATIC METHOD — belongs to class, no 'this' reference
    // Use when: operation doesn't need instance state (utility, factory, math)
    public static int max(int a, int b) {
        return (a > b) ? a : b;
    }

    // ─── PASS-BY-VALUE (Java is ALWAYS pass-by-value) ─────────────────
    // For primitives: value is COPIED. Caller's variable is unaffected.
    public static void tryToDouble(int x) {
        x = x * 2;   // modifies local copy only
    }

    // For objects: the REFERENCE (address) is copied.
    // The method gets a copy of the pointer, pointing to the SAME heap object.
    // You CAN mutate the object's state. You CANNOT make the caller's variable point elsewhere.
    public static void addElement(java.util.List<String> list, String item) {
        list.add(item); // mutates the object the reference points to — VISIBLE to caller
    }

    public static void replaceList(java.util.List<String> list) {
        list = new java.util.ArrayList<>(); // assigns local copy of reference — caller UNAFFECTED
    }

    // ─── VARARGS (Variable Arguments) ────────────────────────────────
    // Allows passing zero or more arguments of the same type
    // Internally, varargs become an array
    // Must be the LAST parameter
    public static int sum(int... numbers) { // int[] numbers effectively
        int total = 0;
        for (int n : numbers) total += n;
        return total;
    }
    // Calling: sum(), sum(1), sum(1,2,3), sum(new int[]{1,2,3})

    // ─── METHOD OVERLOADING ────────────────────────────────────────
    // Same name, different parameter list. Resolved at COMPILE TIME.
    public static double add(double a, double b) { return a + b; }
    public static int add(int a, int b) { return a + b; }
    public static int add(int a, int b, int c) { return a + b + c; }
    // Return type ALONE does not distinguish overloads — compile error if only return type differs

    // ─── RECURSIVE METHOD ─────────────────────────────────────────────
    // A method that calls itself. Requires a BASE CASE to terminate.
    // Each recursive call adds a new Stack Frame.
    public static long factorial(int n) {
        if (n <= 1) return 1;            // BASE CASE — prevents infinite recursion
        return n * factorial(n - 1);     // RECURSIVE CASE
    }
    // factorial(4) → 4 * factorial(3) → 4 * 3 * factorial(2) → 4 * 3 * 2 * 1 = 24
    // Stack: factorial(4) → factorial(3) → factorial(2) → factorial(1) → returns 1

    // ─── TAIL RECURSION NOTE ──────────────────────────────────────────
    // Java JVM does NOT optimize tail recursion (unlike Scala/Haskell).
    // Deep recursion (>~10,000 levels) causes StackOverflowError.
    // Always consider iterative solutions for deep recursion in Java.

    // ─── FINAL METHOD ────────────────────────────────────────────────
    // Cannot be overridden by subclasses
    public final void criticalOperation() {
        // subclasses cannot change this behavior
    }

    // ─── ABSTRACT METHOD (in abstract class / interface) ─────────────
    // Declared but not implemented — subclass MUST provide implementation
    // public abstract void process(); // only in abstract class

    // ─── SYNCHRONIZED METHOD ─────────────────────────────────────────
    // Only one thread can execute this at a time per object instance
    public synchronized void threadSafeOperation() {
        // thread-safe access to shared state
    }

    // ─── NATIVE METHOD ───────────────────────────────────────────────
    // Implemented in C/C++ via JNI, declared with 'native' keyword
    // public native void nativeOperation();

    public static void main(String[] args) {
        // Pass-by-value demo
        int x = 10;
        tryToDouble(x);
        System.out.println(x); // still 10 — not doubled

        java.util.List<String> myList = new java.util.ArrayList<>();
        addElement(myList, "Alice");
        System.out.println(myList); // [Alice] — mutation visible

        replaceList(myList);
        System.out.println(myList); // [Alice] — replacement NOT visible

        // Varargs
        System.out.println(sum());          // 0
        System.out.println(sum(1, 2, 3));   // 6
        System.out.println(sum(1, 2, 3, 4, 5)); // 15

        // Overloading
        System.out.println(add(2, 3));      // int version: 5
        System.out.println(add(2.0, 3.0));  // double version: 5.0

        // Recursion
        System.out.println(factorial(5)); // 120
    }
}
```

#### Stack Frame Visualization for Recursion

```
factorial(3) call stack at deepest point:

Thread's JVM Stack (grows downward)
┌─────────────────────────────┐
│ main()  frame               │ ← bottom
├─────────────────────────────┤
│ factorial(3) frame          │
│   local: n=3                │
│   waiting for factorial(2)  │
├─────────────────────────────┤
│ factorial(2) frame          │
│   local: n=2                │
│   waiting for factorial(1)  │
├─────────────────────────────┤
│ factorial(1) frame          │ ← top (currently executing)
│   local: n=1                │
│   returns 1                 │
└─────────────────────────────┘
```

---

### ⚠️ Common Mistakes

1. **Return type confusion with void:** Methods returning `void` cannot be used in expressions. `int x = printSomething()` is a compile error if `printSomething` is `void`.
2. **Overloading vs Overriding:** Overloading = same class, same name, different params (compile-time). Overriding = subclass redefines parent method (runtime). These are fundamentally different.
3. **Varargs with null:** `sum(null)` passes `null` as the entire array, not as an element. Use `sum((int[]) null)` explicitly if you want to pass null.
4. **Mutable object parameters:** Mutating an object parameter affects the caller's object. This is often unintended. Prefer immutable objects or defensive copies.
5. **Infinite recursion:** Forgetting the base case or writing a base case that is never reached causes `StackOverflowError`.

---

### 🎯 Best Practices

1. Methods should do **one thing** (Single Responsibility). A method longer than ~20 lines often needs splitting.
2. Use **meaningful names**: `calculateMonthlyPayment()` not `calc()`.
3. Prefer returning values over modifying parameters — it makes code easier to reason about.
4. Use `static` for methods that don't need instance state. This makes intent clear and enables calling without an object.
5. Limit method parameters to 3–4. More than that suggests the parameters belong in an object.

---

## 1.7 Memory Model – Stack vs Heap

### 📖 Definition

Java uses two primary memory regions for program execution:
- **Stack:** Stores method call frames — local variables, parameters, return addresses. One stack per thread. LIFO (Last In, First Out). Fast allocation/deallocation.
- **Heap:** Stores all objects and arrays. Shared across all threads. Managed by the Garbage Collector. Slower allocation than stack.

---

### 🔍 Deep Technical Explanation

```
COMPLETE MEMORY MODEL DIAGRAM
═══════════════════════════════════════════════════════════════════

Thread 1 Stack          Thread 2 Stack          Shared Heap
┌──────────────┐        ┌──────────────┐        ┌─────────────────────────────┐
│ main() frame │        │ run() frame  │        │  String "Hello"              │
│  args: ref───┼───────────────────────┼────────→│  id: 1001                   │
│  obj1: ref───┼──────┐                │         │                             │
└──────────────┘      │                │        │  MyObject (id:1001)          │
│ compute()frame│      └──→ obj1.field │        │  ┌────────────────────┐     │
│  x: 5        │                       │        │  │  field1: "Hello"   │     │
│  y: 10       │      Method Area      │        │  │  field2: 42        │     │
│  result: 15  │      ┌──────────────┐ │        │  └────────────────────┘     │
└──────────────┘      │ MyClass.class│ │        │                             │
                      │ static vars  │ │        │  int[] {1,2,3,4,5}          │
                      │ bytecode     │ │        │  ┌─┬─┬─┬─┬─┐               │
                      │ constant pool│ │        │  │1│2│3│4│5│               │
                      └──────────────┘ │        │  └─┴─┴─┴─┴─┘               │
                                       │        └─────────────────────────────┘
═══════════════════════════════════════════════════════════════════
```

```java
public class MemoryModelDemo {

    // Static field → lives in Metaspace (Method Area)
    static int staticCounter = 0;

    // Instance field → lives in Heap (inside object)
    int instanceId;
    String name; // 'name' reference in Heap object; String object also on Heap

    public MemoryModelDemo(int id, String name) {
        this.instanceId = id;
        this.name = name;
        staticCounter++;
    }

    public int compute(int a, int b) {
        // a, b, result → local variables → Stack Frame
        int result = a + b;
        return result;
        // when method returns, this frame is POPPED from stack
        // result is gone (eligible for GC if it were an object)
    }

    public static void main(String[] args) {
        // STACK: 'obj1' is a reference variable (4 or 8 bytes)
        // HEAP:  the MemoryModelDemo object is allocated here
        MemoryModelDemo obj1 = new MemoryModelDemo(1, "Alice");

        // STACK: 'obj2' is another reference variable
        // HEAP:  another separate MemoryModelDemo object
        MemoryModelDemo obj2 = new MemoryModelDemo(2, "Bob");

        // Both stack references can point to the same heap object:
        MemoryModelDemo alias = obj1; // alias and obj1 point to SAME heap object
        alias.instanceId = 999;       // modifies the same object
        System.out.println(obj1.instanceId); // 999 — same object!

        // Nulling a reference doesn't destroy the object — GC does
        alias = null; // alias no longer points to obj1's object; obj1 still does

        // Primitive local variable — only lives on the stack
        int stackVar = 42; // value 42 stored directly in stack frame

        // When main() returns, stackVar is gone,
        // obj1, obj2, alias stack slots are gone
        // But the HEAP objects remain until GC collects them (when no more references)
    }
}
```

#### Escaping References — A Critical Trap

```java
public class EscapeAnalysisDemo {

    // Example of an 'escaping' reference — the internal array leaks outside
    private int[] data;

    // ❌ BAD: Returns direct reference to internal array
    public int[] getData() {
        return data; // caller can modify our internal state!
    }

    // ✅ GOOD: Returns a defensive copy
    public int[] getDataSafe() {
        return java.util.Arrays.copyOf(data, data.length); // new array — mutation-safe
    }
}
```

#### JVM Escape Analysis (Java 6+)

The JIT compiler can detect when an object *never escapes* the method that creates it (not returned, not assigned to a field, not passed to another thread). In this case, the JVM can **allocate the object on the stack** instead of the heap, avoiding GC pressure entirely. This is called **scalar replacement** and is transparent to the developer.

---

### ⚠️ Common Mistakes

1. **Thinking null means "no memory":** `String s = null` still uses stack space for the reference. The heap object it *would* point to simply doesn't exist.
2. **Aliasing bugs:** `List b = a; b.add(x)` also modifies `a` because they're the same heap object.
3. **Memory leaks via static collections:** A `static Map` that grows indefinitely is a leak — the Map (and everything it references) can never be GC'd.
4. **Large arrays in loops:** Creating large arrays inside hot loops floods the heap with short-lived garbage, triggering frequent minor GCs. Pre-allocate and reuse.

---

## 1.8 Garbage Collection Basics

### 📖 Definition

**Garbage Collection (GC)** is the JVM's automatic process of identifying and reclaiming heap memory occupied by objects that are no longer reachable (referenced) by any live thread or static variable.

---

### 💡 Why It Exists

Manual memory management (C/C++ `malloc`/`free`) is error-prone:
- **Memory leaks:** Forgetting to `free` → heap exhaustion.
- **Dangling pointers:** Freeing memory still referenced → crashes.
- **Double-free:** Freeing same memory twice → corruption.

Java's GC eliminates these classes of bugs entirely at the cost of some runtime overhead.

---

### 🔍 Deep Technical Explanation

#### Object Lifecycle

```
1. Allocation:   new MyObject() → object born in Eden Space (Young Gen)
2. Usage:        object referenced and used by threads
3. Minor GC:     Eden fills up → GC runs, finds unreachable objects
                 Reachable survivors → move to Survivor space (S0)
4. Aging:        objects that survive more GC cycles age
                 Objects reaching tenure threshold (default: 15 GCs) → promoted to Old Gen
5. Major GC:     Old Gen fills → Full GC runs (Stop-The-World, slow)
6. Finalization: (deprecated) finalize() called before collection — avoid
7. Collection:   memory reclaimed; object gone
```

#### GC Root Types

An object is "reachable" if it can be accessed from any **GC Root**:
- Local variables and parameters on any thread's stack
- Static variables (in Metaspace)
- JNI references (native code)
- Active threads themselves

Everything else is garbage.

#### Generational Hypothesis

Most objects die young (e.g., temporary variables in a loop). Splitting the heap into Young/Old generations allows the GC to collect short-lived objects cheaply (minor GC, fast) without constantly scanning long-lived objects (which would be slow).

#### GC Algorithms Available in HotSpot JVM

| GC | Java Version | Characteristics |
|----|-------------|-----------------|
| Serial GC | All | Single-threaded; for small heaps; `-XX:+UseSerialGC` |
| Parallel GC | Default Java 7/8 | Multi-threaded; throughput-focused; `-XX:+UseParallelGC` |
| G1GC | Default Java 9+ | Balanced throughput/latency; divides heap into regions |
| ZGC | Java 15+ (production) | Sub-millisecond pauses; good for large heaps (TB range) |
| Shenandoah | Java 15+ | Similar to ZGC; RedHat origin |

#### Triggering GC

```java
// Suggestion to GC — JVM may ignore this
System.gc();

// More forceful (still not guaranteed) — call finalizers too
Runtime.getRuntime().gc();

// DON'T rely on either of these in production code.
// Trust the GC to manage memory automatically.
```

#### Memory Leak Example and Fix

```java
// ❌ MEMORY LEAK: static collection grows forever
public class Leaky {
    private static final java.util.List<byte[]> leak = new java.util.ArrayList<>();

    public void processRequest() {
        leak.add(new byte[1024 * 1024]); // adds 1MB every call — never removed
        // over time: OutOfMemoryError: Java heap space
    }
}

// ✅ FIX: use bounded cache, WeakReference, or proper lifecycle management
public class Fixed {
    // WeakHashMap: entries are GC'd when keys have no other strong references
    private static final java.util.Map<String, Object> cache =
        new java.util.WeakHashMap<>();

    // Or simply limit size:
    private static final int MAX_SIZE = 1000;
    private static final java.util.Deque<byte[]> bounded =
        new java.util.ArrayDeque<>(MAX_SIZE);

    public void processRequest(String key, Object value) {
        if (bounded.size() >= MAX_SIZE) bounded.poll(); // remove oldest
        cache.put(key, value);
    }
}
```

---

### ⚠️ Common Mistakes

1. **Calling `System.gc()` in production:** It hints the JVM but is unreliable. Trust the GC. Calling it can actually trigger a Full GC and cause latency spikes.
2. **Implementing `finalize()`:** Deprecated since Java 9. The GC makes no timing guarantee on when (or if) `finalize()` runs. Use `Cleaner` or try-with-resources instead.
3. **Static caches without eviction:** Static `Map<K,V>` that grows without bounds is a classic memory leak. Use `WeakHashMap`, `SoftReference`, or a proper cache library (Caffeine, Guava Cache).
4. **Listeners not removed:** Registering an event listener (observer) that is never unregistered keeps the listener (and everything it references) alive. Classic Android/Swing memory leak.

---

### 🔄 Java Version Evolution

| Version | Change |
|---------|--------|
| Java 7  | G1GC available but not default |
| Java 8  | G1GC recommended; PermGen → Metaspace eliminates PermGen OOM |
| Java 9  | G1GC becomes default; `finalize()` deprecated path begins |
| Java 11 | Epsilon GC (no-op, for testing); ZGC experimental |
| Java 15 | ZGC and Shenandoah production-ready |
| Java 18 | `finalize()` deprecated for removal |
| Java 21 | Generational ZGC (improved young/old generation support) |

---

### 🎯 Best Practices

1. **Size your heap correctly:** Set `-Xms` = `-Xmx` on servers to avoid heap resizing pauses.
2. **Use G1GC for most applications** (default Java 9+). Switch to ZGC for very large heaps (>32GB) or strict latency requirements.
3. **Profile before optimizing:** Use `jmap -histo:live <pid>` or VisualVM to find what's consuming memory. Don't guess.
4. **Avoid object creation in hot loops:** Reuse objects (e.g., `StringBuilder`, pooled buffers) in performance-critical paths.
5. **Understand your GC logs:** Enable `-Xlog:gc*` (Java 9+) or `-XX:+PrintGCDetails` (older) in development/staging to understand GC behavior before hitting production.

---

### ❓ Interview Q&A

**Q1: What is the difference between Stack and Heap memory in Java?**
> The Stack stores method call frames (local variables, parameters, return addresses) — one per thread, LIFO, fast, automatically managed by the call sequence. The Heap stores all objects and arrays — shared across threads, managed by GC, slower. Stack memory is deallocated when a method returns; heap memory is deallocated when no more references point to the object.

**Q2: Can you force garbage collection in Java?**
> You can *request* it with `System.gc()` or `Runtime.getRuntime().gc()`, but the JVM is free to ignore the request. In practice, `System.gc()` usually triggers a Full GC, which can cause significant latency pauses. Never rely on explicit GC calls in production code. Trust the JVM's automatic GC.

**Q3: What is a memory leak in Java? Give an example.**
> A memory leak occurs when objects are no longer needed but remain reachable (referenced), preventing the GC from collecting them. Example: a static `List` that keeps accumulating objects without ever removing them. The GC cannot collect those objects because the static field is always a GC root. Common sources: unbounded caches, unremoved event listeners, non-closed resources holding object references.

**Q4: What is the generational hypothesis in GC?**
> The generational hypothesis observes that most objects die young (are used briefly and then abandoned). GC algorithms exploit this by dividing the heap into Young Generation (for new, short-lived objects) and Old Generation (for long-lived objects). Minor GC (Young Gen only) runs frequently and cheaply. Major/Full GC (Old Gen) runs rarely and expensively. This design makes GC efficient for typical Java application object lifecycle patterns.

**Q5: What is the difference between minor GC, major GC, and full GC?**
> Minor GC collects only the Young Generation (Eden + Survivor spaces). It is fast (milliseconds) and frequent. Major GC collects the Old Generation. Full GC collects the entire heap (Young + Old + Metaspace). Full GC is the slowest — it often causes Stop-The-World pauses measurable in seconds for large heaps. Modern GCs like G1GC and ZGC work hard to minimize STW pauses by doing most work concurrently with application threads.

---

*End of PART 1 – JAVA FUNDAMENTALS*

*Type **continue** to proceed to PART 2 – CORE OOP CONCEPTS.*

---

# PART 2 – CORE OOP CONCEPTS

> OOP is not a set of features — it is a way of thinking. Every concept in this part exists to model reality more faithfully, manage complexity, and make large systems maintainable.

---

## 2.1 Classes and Objects – Deep Dive

### 📖 Definition

A **class** is a blueprint — a compile-time template that defines the structure (fields) and behavior (methods) of objects. An **object** is a runtime instance of a class — a concrete entity with its own identity, state, and behavior, allocated on the JVM heap.

---

### 💡 Why It Exists

Before OOP, programs were organized as procedures acting on separate data. As programs grew, data and the functions operating on it drifted apart — spaghetti code where any function could modify any data. OOP solves this by **bundling data and behavior together** in a class, creating a self-contained, reusable unit with clear boundaries.

---

### 🌍 Real-World Analogy

A `BankAccount` class is like a bank's legal definition of an account — it specifies data held (owner, balance, account number) and what you can do (deposit, withdraw, check balance). Every actual account is an **object** — Alice's with $5,000, Bob's with $12,000. The definition is one; the instances are many.

---

### 🔍 Deep Technical Explanation

#### Object Memory Layout in HotSpot JVM

Every heap object has a **header** followed by its fields:

```
Object Header (8–16 bytes)
┌──────────────────────────────────────────────────────┐
│  Mark Word (8 bytes on 64-bit JVM)                   │
│  hashCode (31 bits) | GC age (4 bits) | lock state   │
│  Class Pointer (4–8 bytes) → Metaspace class metadata│
│  Array Length (4 bytes — arrays only)                │
└──────────────────────────────────────────────────────┘
Instance Fields
┌──────────────────────────────────────────────────────┐
│  int id         (4 bytes)                            │
│  [4 bytes padding for alignment]                     │
│  String name    (8 bytes — compressed oop reference) │
│  double balance (8 bytes)                            │
└──────────────────────────────────────────────────────┘
Minimum object size: 16 bytes (even new Object() = 16 bytes)
```

**Object Identity:** `System.identityHashCode(obj)` returns the identity hash (based on address, cached in Mark Word after first call). Never changes even if `hashCode()` is overridden.

#### Complete Class Anatomy

```java
public class BankAccount {

    // CLASS (STATIC) VARIABLES — ONE copy in Metaspace, shared by all instances
    private static int nextAccountNumber = 1000;
    private static final String BANK_NAME = "JavaBank"; // constant: inlined by compiler

    // INSTANCE VARIABLES — on the Heap, INSIDE each object; JVM auto-initializes (0/null/false)
    private final int accountNumber;   // final: set once in constructor, never changes
    private final String ownerName;
    private double balance;

    // CONSTRUCTOR
    public BankAccount(String ownerName, double initialDeposit) {
        this.accountNumber = nextAccountNumber++;
        this.ownerName = ownerName;
        this.balance = initialDeposit;
    }

    // INSTANCE METHODS
    public void deposit(double amount) {
        validateAmount(amount, "Deposit");
        this.balance += amount;
        logTransaction("DEPOSIT", amount);
    }

    public void withdraw(double amount) {
        validateAmount(amount, "Withdrawal");
        if (amount > this.balance)
            throw new IllegalArgumentException("Insufficient funds: balance=" + balance);
        this.balance -= amount;
        logTransaction("WITHDRAWAL", amount);
    }

    // PRIVATE HELPERS — implementation detail; hidden from callers
    private void validateAmount(double amount, String op) {
        if (amount <= 0) throw new IllegalArgumentException(op + " must be positive");
    }

    private void logTransaction(String type, double amount) {
        System.out.printf("[%s] #%d | %s: $%.2f | Balance: $%.2f%n",
            BANK_NAME, accountNumber, type, amount, balance);
    }

    // STATIC METHODS — class-level; no 'this'
    public static String getBankName()             { return BANK_NAME; }
    public static int getTotalAccountsCreated()    { return nextAccountNumber - 1000; }

    // GETTERS
    public int    getAccountNumber() { return accountNumber; }
    public String getOwnerName()     { return ownerName; }
    public double getBalance()       { return balance; }

    // toString — ALWAYS override; default "BankAccount@1a2b3c" is useless
    @Override
    public String toString() {
        return String.format("BankAccount{#%d, owner='%s', balance=$%.2f}",
            accountNumber, ownerName, balance);
    }

    // equals — two accounts with same number are the same account
    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (!(obj instanceof BankAccount)) return false;
        return this.accountNumber == ((BankAccount) obj).accountNumber;
    }

    // hashCode — MUST be consistent with equals
    // If a.equals(b) then a.hashCode() MUST == b.hashCode()
    @Override
    public int hashCode() { return Integer.hashCode(accountNumber); }
}
```

#### Creating and Using Objects

```java
public class BankDemo {
    public static void main(String[] args) {

        // 'new': 1) allocate heap memory 2) zero fields 3) call constructor 4) return reference
        BankAccount alice = new BankAccount("Alice", 1000.00); // Stack: reference; Heap: object
        BankAccount bob   = new BankAccount("Bob",    500.00);

        alice.deposit(200.00);
        alice.withdraw(50.00);
        System.out.println(alice); // BankAccount{#1000, owner='Alice', balance=$1150.00}
        System.out.println(bob);

        // ALIASING — two references, ONE heap object
        BankAccount aliceCopy = alice;
        System.out.println(alice == aliceCopy);      // true  — same heap object
        System.out.println(alice.equals(aliceCopy)); // true

        BankAccount another = new BankAccount("Alice", 1000.00);
        System.out.println(alice == another);        // false — different heap objects
        System.out.println(alice.equals(another));   // false — different account numbers

        BankAccount closed = null;
        // closed.deposit(100); // NullPointerException — no object at null reference

        System.out.println(BankAccount.getBankName());            // "JavaBank" — via class
        System.out.println(BankAccount.getTotalAccountsCreated()); // 3
    }
}
```

---

### ❌ Without Classes (Procedural Anti-Pattern)

```java
public class BadBank {
    static String[] ownerNames = new String[100];
    static double[] balances   = new double[100];

    static void withdraw(int idx, double amount) {
        balances[idx] -= amount; // no validation — balance can reach -infinity
    }

    public static void main(String[] args) {
        ownerNames[0] = "Alice"; balances[0] = 1000.0;
        withdraw(0, 5000); // Balance: -4000. Nothing stopped this.
        System.out.println(balances[0]); // -4000.0
    }
}
```

---

### ⚠️ Common Mistakes

1. **Not overriding `equals`/`hashCode` together:** Breaks `HashMap`/`HashSet`. Always override both.
2. **`toString()` returning `null`:** Causes NPE in string concatenation. Always return non-null String.
3. **Mutable `public` fields:** Bypasses all business rules. Always `private`.
4. **Overriding only `equals`:** Two equal objects get different hash codes → broken hash-based collections.

---

### 🔄 Java Version Evolution

| Version | Change |
|---------|--------|
| Java 14 | Records (preview) — immutable data classes with auto-generated accessors |
| Java 16 | Records finalized |
| Java 17 | Sealed classes — restrict which classes can extend |

---

### ❓ Interview Q&A

**Q1: What is the difference between a class and an object?**
> A class is a compile-time blueprint in Metaspace. An object is a runtime heap instance. A class exists once; millions of objects can be instantiated from it.

**Q2: What is the `equals`/`hashCode` contract?**
> If `a.equals(b)` is `true`, then `a.hashCode()` MUST equal `b.hashCode()`. The reverse is not required (hash collisions are allowed). Violating this contract breaks `HashMap`, `HashSet`, and `Hashtable`. Always override both methods together.

**Q3: What does `new` do at the JVM level?**
> Executes the JVM `new` bytecode: allocates heap memory (object header + field space), zeros all fields to defaults, executes the constructor to set actual values, returns a reference to the new object.

**Q4: What is `System.identityHashCode()` and how does it relate to the Mark Word?**
> Returns the original identity hash code — computed once and cached in the object's Mark Word. Never changes even after GC compaction or if `hashCode()` is overridden. Used to identify an object's original identity across its lifetime.

---

## 2.2 Constructors – All Types, Chaining, Best Practices

### 📖 Definition

A **constructor** is a special method invoked by `new`. It has the same name as the class, no return type, and initializes the object to a valid state.

---

### 💡 Why It Exists

Without a constructor, fields would be at JVM defaults (0, null, false). A constructor ensures every object starts in a **valid, meaningful state** — you cannot create a `BankAccount` without an owner. It is the object's gatekeeper.

---

### 🌍 Real-World Analogy

A factory's mandatory assembly checklist. Before any car leaves the line: engine installed, wheels attached, safety checks passed. Every car is guaranteed to meet these requirements. The constructor enforces the same guarantee for every object.

---

### 🔍 Deep Technical Explanation

```java
public class Person {

    private String name;
    private int    age;
    private String email;

    // 1. PARAMETERIZED CONSTRUCTOR — the "primary" constructor with full validation
    public Person(String name, int age, String email) {
        if (name == null || name.isBlank()) throw new IllegalArgumentException("Name blank");
        if (age < 0 || age > 150)           throw new IllegalArgumentException("Bad age: " + age);
        if (!email.contains("@"))           throw new IllegalArgumentException("Bad email");
        this.name  = name;    // this.name = field; name = parameter (disambiguation)
        this.age   = age;
        this.email = email;
    }

    // 2. NO-ARG CONSTRUCTOR — delegates to primary via this()
    public Person() {
        this("Unknown", 0, "none@none.com"); // MUST be first statement
    }

    // 3. CONVENIENCE CONSTRUCTORS — chain to primary; avoid duplicating validation
    public Person(String name) {
        this(name, 0, "none@none.com");
    }

    public Person(String name, int age) {
        this(name, age, "none@none.com");
    }

    // 4. COPY CONSTRUCTOR — deep copy of another Person
    public Person(Person other) {
        this(other.name, other.age, other.email);
    }

    @Override
    public String toString() {
        return "Person{name='" + name + "', age=" + age + ", email='" + email + "'}";
    }
}
```

#### Constructor Execution Order — Critical

```java
class Parent {
    static { System.out.println("1. Parent static init — runs ONCE on class load"); }
    { System.out.println("3. Parent instance init block — runs on every new"); }
    Parent() { System.out.println("4. Parent constructor body"); }
}

class Child extends Parent {
    static { System.out.println("2. Child static init — runs ONCE"); }
    { System.out.println("5. Child instance init block"); }
    Child() {
        // super() automatically inserted here if not explicit
        System.out.println("6. Child constructor body");
    }
}

// Output of new Child():
// 1. Parent static init
// 2. Child static init
// --- Creating instance ---
// 3. Parent instance init block
// 4. Parent constructor body
// 5. Child instance init block
// 6. Child constructor body
// (Static inits do NOT run again for second new Child())
```

#### Singleton — Private Constructor + Double-Checked Locking

```java
public class DatabaseConnection {
    // volatile: ensures all threads see fully constructed instance (Java Memory Model)
    private static volatile DatabaseConnection instance;
    private final String url;

    private DatabaseConnection() {
        this.url = System.getenv().getOrDefault("DB_URL", "jdbc:h2:mem:test");
    }

    public static DatabaseConnection getInstance() {
        if (instance == null) {                         // 1st check — no lock (fast path)
            synchronized (DatabaseConnection.class) {   // acquire class-level lock
                if (instance == null) {                 // 2nd check — inside lock (safe)
                    instance = new DatabaseConnection();
                }
            }
        }
        return instance;
    }
}
```

#### Utility Class Pattern

```java
public final class MathUtils {
    private MathUtils() {
        throw new AssertionError("MathUtils cannot be instantiated");
        // Even if accessed via reflection, this prevents instantiation
    }

    public static int clamp(int v, int min, int max) { return Math.max(min, Math.min(max, v)); }
    public static boolean isPrime(int n) {
        if (n < 2) return false;
        for (int i = 2; i * i <= n; i++) if (n % i == 0) return false;
        return true;
    }
}
```

---

### ⚠️ Common Mistakes

1. **Return type on constructor:** `public void Person()` is a regular method named `Person`, never called as a constructor. Compiles silently — a time-bomb.
2. **`this()` not first:** Any code before `this(...)` is a compile error.
3. **Calling overridable methods in constructor:** Child overrides run before child fields are initialized.

```java
class Base {
    Base() { init(); }       // DANGEROUS — calls overridden version
    void init() {}
}
class Child extends Base {
    private int value = 42;
    @Override void init() {
        System.out.println(value); // prints 0, not 42 — child not yet initialized!
    }
}
```

4. **Losing the default no-arg constructor:** Adding any explicit constructor removes the compiler-generated default. JPA/Hibernate requires a no-arg constructor — omitting it causes runtime failures.

---

### ❓ Interview Q&A

**Q1: Can a constructor be `private`? When?**
> Yes. Used for: Singleton (one instance), utility classes (no instance needed), factory method patterns (creation via static methods).

**Q2: What is constructor chaining and why use it?**
> `this(...)` calls another constructor in the same class. Centralizes validation logic — write it once in the primary constructor, delegate from simpler ones. Follows DRY.

**Q3: Why is calling overridable methods from a constructor dangerous?**
> When parent constructor runs, child fields are still at defaults (0/null). The overriding child method runs before the child is initialized — accessing fields that appear set (like `int value = 42`) but are actually still 0.

---

## 2.3 The `this` Keyword – All 5 Uses

### 📖 Definition

`this` is a reference to the **current object** — the specific instance on which a method or constructor executes. Implicitly passed to every non-static method by the JVM.

---

### 🔍 All 5 Uses with Examples

```java
public class ThisKeyword {

    private String name;
    private int    age;

    // USE 1: Disambiguate field from parameter (most common)
    public ThisKeyword(String name, int age) {
        this.name = name;  // 'this.name' = field; 'name' = parameter
        this.age  = age;   // without 'this', 'age = age' is a no-op self-assignment
    }

    // USE 2: Call another constructor — MUST be first statement
    public ThisKeyword(String name) {
        this(name, 0);    // delegates to ThisKeyword(String, int)
    }

    // USE 3: Pass current object as argument to another method
    public void registerWith(Registry registry) {
        registry.register(this); // pass THIS object to the registry
    }

    // USE 4: Return current object — enables fluent/builder-style APIs
    public ThisKeyword setName(String name) { this.name = name; return this; }
    public ThisKeyword setAge(int age)      { this.age  = age;  return this; }

    // USE 5: Outer.this — distinguish inner from outer instance
    class Inner {
        private String name = "Inner";
        void show() {
            System.out.println("Inner name: "  + name);           // Inner's name
            System.out.println("Outer name: "  + ThisKeyword.this.name); // outer's name
        }
    }

    public static void main(String[] args) {
        // Fluent API via 'return this'
        ThisKeyword person = new ThisKeyword("Alice")
            .setName("Alice Wonder")
            .setAge(28);
        System.out.println(person.name + ", " + person.age); // Alice Wonder, 28
    }
}
```

---

### ⚠️ Common Mistakes

1. **`this` in static method:** No instance exists in static context — compile error.
2. **Circular `this()` chains:** A calls `this(...)` to B which calls back to A — compiler rejects.
3. **Overusing `this.`:** Unnecessary when no parameter/local shadows the field. Only add for clarity.

---

## 2.4 The `static` Keyword – Variables, Methods, Blocks, Nested Classes

### 📖 Definition

`static` means "belonging to the class, not to any instance." Static members exist from class load to class unload.

---

### 🔍 Deep Technical Explanation

```java
public class StaticKeyword {

    // STATIC VARIABLE — ONE copy in Metaspace, shared across ALL instances
    private static int instanceCount = 0;
    public  static final double E = 2.71828182845; // constant — SCREAMING_SNAKE_CASE

    // STATIC INITIALIZER BLOCK — runs ONCE when class first loads (before any new/static call)
    static {
        System.out.println("Class loading: static block runs once");
        // Load config, register JDBC drivers, validate environment, etc.
    }

    // INSTANCE VARIABLE — each object has its own copy on the Heap
    private int id;

    // INSTANCE INITIALIZER BLOCK — runs on every new, before constructor body
    {
        id = ++instanceCount;  // assign unique ID to this instance
    }

    // STATIC METHOD — no 'this'; can access only static members
    public static int getInstanceCount() { return instanceCount; }

    // STATIC FACTORY METHOD — controlled creation; better naming than constructors
    public static StaticKeyword create() { return new StaticKeyword(); }

    // INSTANCE METHOD — access both static and instance members
    public void printInfo() {
        System.out.println("Instance #" + id + " of " + instanceCount + " total");
    }

    // STATIC NESTED CLASS — logically grouped; no reference to outer instance
    // Can access only static members of the outer class
    public static class Config {
        private String setting;
        public Config(String setting) { this.setting = setting; }
        public String getSetting() { return setting; }
        public void report() {
            System.out.println("Count: " + instanceCount); // static access — OK
            // System.out.println(id); // COMPILE ERROR — id is instance member
        }
    }
}
```

#### Static Import

```java
import static java.lang.Math.sqrt;
import static java.lang.Math.PI;

public class Geometry {
    public static void main(String[] args) {
        double circleArea = PI * 5 * 5;        // no Math. prefix needed
        double hypotenuse = sqrt(9.0 + 16.0);  // no Math. prefix needed
        System.out.printf("Area=%.4f, Hyp=%.4f%n", circleArea, hypotenuse);
    }
}
```

---

### ⚠️ Common Mistakes

1. **Instance access from static:** `public static void main` cannot directly call instance methods — no `this`. Create an object first.
2. **`instanceCount++` in concurrent code:** Not atomic. Use `AtomicInteger.incrementAndGet()`.
3. **Static methods appear polymorphic but are not:** Dispatched at compile time by declared type.

---

### ❓ Interview Q&A

**Q1: Can a static method access instance variables?**
> No. Static methods have no `this` — they can only access other static members. To use instance state, accept an object reference as a parameter.

**Q2: Can you override a static method?**
> No — method hiding, not overriding. Dispatch is compile-time based on declared type. `Animal a = new Dog(); a.staticMethod()` calls Animal's static method.

**Q3: What happens if a static initializer throws an exception?**
> Wrapped in `ExceptionInInitializerError`. All subsequent uses of the class throw `NoClassDefFoundError` until the JVM is restarted.

---

## 2.5 Encapsulation – Data Hiding, Getters/Setters, Real Design

### 📖 Definition

**Encapsulation** bundles data (fields) and behavior (methods) in a class while restricting direct external access — exposing data only through a controlled interface.

---

### 🌍 Real-World Analogy

A vending machine: interact via buttons and coin slot (public interface). The internal mechanism is hidden. You cannot grab products directly or manipulate the coin counter. Rules are enforced: pay first, then receive. Encapsulation enforces the same discipline for objects.

---

### 🔍 Deep Technical Explanation

```java
// ❌ WITHOUT ENCAPSULATION — invalid state easily created
public class BadEmployee {
    public String name;
    public double salary; // anyone sets to -99999 — no validation possible
    public int    age;    // anyone sets to 999 — no validation possible
}

// ✅ WITH ENCAPSULATION — controlled, validated access
public class Employee {

    private String name;
    private double salary;
    private int    age;
    private final int employeeId;
    private static int nextId = 1000;

    public Employee(String name, double salary, int age) {
        this.employeeId = nextId++;
        setName(name);     // reuse setter validation in constructor
        setSalary(salary);
        setAge(age);
    }

    // GETTERS — read-only access
    public String getName()       { return name; }
    public double getSalary()     { return salary; }
    public int    getAge()        { return age; }
    public int    getEmployeeId() { return employeeId; }

    // SETTERS — validated write access
    public void setName(String name) {
        if (name == null || name.isBlank())
            throw new IllegalArgumentException("Name cannot be blank");
        this.name = name.trim(); // normalize: strip whitespace
    }

    public void setSalary(double salary) {
        if (salary < 0 || salary > 10_000_000)
            throw new IllegalArgumentException("Salary out of valid range: " + salary);
        this.salary = salary;
    }

    public void setAge(int age) {
        if (age < 18 || age > 100)
            throw new IllegalArgumentException("Age must be 18–100: " + age);
        this.age = age;
    }

    // BUSINESS METHOD — not just a setter; encodes business rules
    public void applyRaise(double pct) {
        if (pct <= 0 || pct > 100)
            throw new IllegalArgumentException("Raise must be 1–100%: " + pct);
        this.salary *= (1 + pct / 100.0);
    }

    @Override
    public String toString() {
        return String.format("Employee{id=%d, name='%s', salary=%.2f, age=%d}",
            employeeId, name, salary, age);
    }
}
```

#### Rich Domain Model vs Anemic Model

```java
// ❌ ANEMIC MODEL: just a data bag — all setters, no behavior
class AnOrder {
    private String status;
    public void setStatus(String s) { this.status = s; } // caller sets "SHIPPED" directly
    // No validation. Caller decides what status transitions are valid — wrong!
}

// ✅ RICH DOMAIN MODEL: behavior encodes business rules
public class Order {
    public enum Status { PENDING, CONFIRMED, SHIPPED, DELIVERED, CANCELLED }
    private Status status = Status.PENDING;

    public void confirm() {
        if (status != Status.PENDING)
            throw new IllegalStateException("Cannot confirm: " + status);
        status = Status.CONFIRMED;
    }

    public void ship() {
        if (status != Status.CONFIRMED)
            throw new IllegalStateException("Cannot ship: " + status);
        status = Status.SHIPPED;
    }

    public void cancel() {
        if (status == Status.SHIPPED || status == Status.DELIVERED)
            throw new IllegalStateException("Cannot cancel: " + status);
        status = Status.CANCELLED;
    }

    public Status getStatus() { return status; }
    // No setStatus() — status transitions are controlled by business methods
}
```

#### Defensive Copying — Protecting Mutable Internal State

```java
import java.util.*;

public class Team {
    private final String       name;
    private final List<String> members;

    public Team(String name, List<String> members) {
        this.name    = name;
        this.members = new ArrayList<>(members); // defensive copy — we OWN our data
    }

    // ❌ BAD: leaks internal reference — caller can mutate freely
    // public List<String> getMembers() { return members; }

    // ✅ GOOD: unmodifiable view — callers can read, not mutate
    public List<String> getMembers() {
        return Collections.unmodifiableList(members);
        // Java 9+: return List.copyOf(members);
    }

    public void addMember(String member) {
        if (member == null || member.isBlank())
            throw new IllegalArgumentException("Invalid member name");
        members.add(member); // controlled mutation through our own method
    }
}
```

---

### ⚠️ Common Mistakes

1. **Public fields:** `public double balance` — anyone can set to -999. Always `private`.
2. **Getters returning mutable object references:** `return members` — caller can `clear()` it.
3. **Setters that silently ignore invalid input:** `if (age < 0) return;` — fail loudly with exceptions.
4. **Anemic domain model:** All getters/setters, no behavior. Business logic bleeds into caller classes.

---

### ❓ Interview Q&A

**Q1: What is the difference between encapsulation and data hiding?**
> Data hiding (`private` fields) is the *mechanism*. Encapsulation is the broader *principle* — hiding data AND providing controlled access through methods that enforce invariants.

**Q2: Why is returning a mutable collection from a getter dangerous?**
> The caller can mutate it directly, bypassing any validation. `team.getMembers().clear()` empties the team silently. Return `Collections.unmodifiableList()` or `List.copyOf()`.

**Q3: What is an anemic domain model?**
> A class that is a data bag with getters/setters but no real behavior. Business logic lives in external service classes that set fields directly. Rich domain models encode business rules in methods, keeping objects responsible for their own validity.

---

## 2.6 Inheritance – All Types, Constructor Chaining, IS-A

### 📖 Definition

**Inheritance** allows a child class to acquire properties and behaviors of a parent class, establishing an IS-A relationship. The child extends the parent and can add fields/methods or override existing ones.

---

### 🌍 Real-World Analogy

A `GoldenRetriever` IS-A `Dog` IS-A `Mammal` IS-A `Animal`. It inherits breathing from Mammal, barking from Dog, and adds its own guide-dog behavior — without redefining "has a heartbeat" from scratch.

---

### 🔍 Deep Technical Explanation

```java
// PARENT CLASS
public class Animal {
    protected String name;
    protected int    age;
    private   double weight; // private: NOT directly accessible in child

    public Animal(String name, int age, double weight) {
        this.name = name; this.age = age; this.weight = weight;
    }

    public void eat()    { System.out.println(name + " is eating."); }
    public void sleep()  { System.out.println(name + " is sleeping."); }
    public String makeSound() { return "..."; }
    public String getName()   { return name; }
    protected double getWeight() { return weight; }

    @Override
    public String toString() {
        return getClass().getSimpleName() +
               "{name='" + name + "', age=" + age + ", weight=" + weight + "}";
    }
}

// CHILD CLASS
public class Dog extends Animal {
    private String breed;

    public Dog(String name, int age, double weight, String breed) {
        super(name, age, weight); // MUST be first — calls Animal(String,int,double)
        this.breed = breed;
    }

    @Override  // compile-time check: confirms this IS overriding, not accidentally overloading
    public String makeSound() { return "Woof!"; }

    public void fetch(String item) {
        // 'name' accessible because protected in Animal
        System.out.println(name + " fetches the " + item + "!");
    }

    public String getBreed() { return breed; }

    @Override
    public String toString() {
        return super.toString() + ", breed='" + breed + "'";
        // super.toString() reuses Animal's formatting — DRY
    }
}

// MULTI-LEVEL INHERITANCE: GoldenRetriever → Dog → Animal
public class GoldenRetriever extends Dog {

    public GoldenRetriever(String name, int age, double weight) {
        super(name, age, weight, "Golden Retriever"); // calls Dog(String,int,double,String)
    }

    @Override
    public String makeSound() { return "Woof Woof!"; } // overrides Dog's override

    public void guide() { System.out.println(name + " is guiding its owner."); }
}

// DEMO
public class InheritanceDemo {
    public static void main(String[] args) {
        GoldenRetriever buddy = new GoldenRetriever("Buddy", 3, 30.5);
        // Constructor order: Animal → Dog → GoldenRetriever

        buddy.eat();          // inherited from Animal: "Buddy is eating."
        buddy.fetch("ball");  // inherited from Dog: "Buddy fetches the ball!"
        buddy.guide();        // own method: "Buddy is guiding its owner."
        System.out.println(buddy.makeSound()); // GoldenRetriever override: "Woof Woof!"
        System.out.println(buddy);             // toString from Dog (which calls Animal)
    }
}
```

#### IS-A vs HAS-A — The Most Critical Design Decision

```java
// ✅ IS-A → Inheritance is appropriate
class GoldenRetriever extends Dog { }

// ❌ IS-NOT-A → Never extend for code reuse alone
// java.util.Stack extends Vector — a famous Java OOP mistake
// Stack inherits get(index), add(index,element), etc. — nonsensical for a stack!

// ✅ HAS-A → Use Composition for code reuse
class Car {
    private Engine       engine;       // Car HAS-A Engine
    private Transmission transmission; // Car HAS-A Transmission
    // Car delegates to Engine for propulsion — does NOT extend Engine
    public void accelerate() { engine.providePower(); }
}
```

#### Dynamic Dispatch — vtable Internals

```
Each class has a vtable (virtual method table) in Metaspace:

Animal vtable:         Dog vtable:          GoldenRetriever vtable:
makeSound → Animal.ms  makeSound → Dog.ms   makeSound → GR.ms
eat       → Animal.eat  eat      → Animal.eat  eat    → Animal.eat
sleep     → Animal.sl  sleep    → Animal.sl  sleep   → Animal.sl

Animal a = new GoldenRetriever("Buddy", 3, 30.0);
a.makeSound();
→ JVM reads Class Pointer from Buddy's object header
→ Finds GoldenRetriever's vtable in Metaspace
→ makeSound entry → GoldenRetriever.makeSound()
→ "Woof Woof!" — even though declared type is Animal
```

---

### ⚠️ Common Mistakes

1. **Inheriting for code reuse without IS-A:** Exposes irrelevant methods, breaks encapsulation. Use composition.
2. **Private fields not accessible in child:** Exist in heap layout but child uses parent's getters.
3. **Forgetting `super()` when parent has no no-arg constructor:** Compile error.
4. **Breaking Liskov Substitution Principle:** Child changes method contract — callers of parent type get unexpected behavior.

---

### ❓ Interview Q&A

**Q1: Does Java support multiple inheritance? How is the diamond problem avoided?**
> Java allows only one `extends` per class — no multiple class inheritance. The diamond problem (ambiguous method from two parents) is avoided at the class level. Java supports multiple *interface* inheritance. If two interfaces share the same default method, the implementing class must override it to resolve the ambiguity.

**Q2: Are private members inherited?**
> They exist in the object's heap layout but are not directly accessible to the child class. The child accesses them only through protected/public methods in the parent.

**Q3: What is the Liskov Substitution Principle?**
> Any parent type instance must be replaceable by a child type instance without breaking program correctness. A `Square extends Rectangle` that makes width and height always equal violates LSP — callers expecting independent dimension control get broken behavior.

---

## 2.7 The `super` Keyword – All Uses

### 📖 Definition

`super` refers to the **parent class** of the current object. Used to call parent constructors, invoke parent's overridden methods, and access parent fields hidden by child fields.

---

### 🔍 All Uses with Code

```java
class Vehicle {
    protected String brand;
    protected int    speed = 0;

    public Vehicle(String brand) { this.brand = brand; }

    public void accelerate(int amount) {
        speed += amount;
        System.out.println(brand + " at " + speed + " km/h");
    }

    public String describe() {
        return "Vehicle{" + brand + ", speed=" + speed + "}";
    }
}

class ElectricCar extends Vehicle {
    private int batteryLevel;
    protected int speed = 200; // hides parent's speed — usually a design mistake; shown for illustration

    // USE 1: super() — call parent constructor; MUST be first statement
    public ElectricCar(String brand, int batteryLevel) {
        super(brand);
        this.batteryLevel = batteryLevel;
    }

    // USE 2: super.method() — call parent's overridden implementation
    @Override
    public void accelerate(int amount) {
        if (batteryLevel <= 10) {
            super.accelerate(amount / 2);  // parent logic with halved power
        } else {
            super.accelerate(amount);       // full parent logic
            batteryLevel -= (amount / 10);  // electric-specific additional logic
        }
    }

    // USE 3: super.field — access parent's hidden field (field hiding — rare; usually wrong)
    public void showSpeeds() {
        System.out.println("Child  speed: " + speed);        // ElectricCar's speed (200)
        System.out.println("Parent speed: " + super.speed);  // Vehicle's actual speed
    }

    // USE 3b: super.toString() — extend parent's output
    @Override
    public String describe() {
        return super.describe() + ", battery=" + batteryLevel + "%";
    }
}
```

---

### ⚠️ Common Mistakes

1. **`super()` not first:** Compile error.
2. **`super` in static method:** No parent instance — compile error.
3. **Field hiding:** Having child and parent fields with the same name (`speed`) is almost always wrong. Rename the child's field.

---

## 2.8 Method Overriding – Rules, Covariant Return, @Override

### 📖 Definition

**Method overriding** occurs when a child class provides a new implementation for a parent method with the **same name, same parameters, and a compatible return type** (same or covariant subtype).

---

### 🔍 Complete Rules

```java
class Parent {
    public    Object process(String s) { return "Parent"; }  // overridable
    protected int    calculate(int x)  { return x * 2; }     // overridable
    private   void   secret()          { }  // NOT overridable — not visible
    public final void fixed()          { }  // NOT overridable — final
    public static void classLevel()    { }  // NOT overridable — static (hiding only)
}

class Child extends Parent {

    // Rule 1: Same method name + same parameter list
    // Rule 2: Covariant return — String IS-A Object (valid; Java 5+)
    @Override
    public String process(String s) { return "Child: " + s; }

    // Rule 3: Access modifier same or WIDER (protected → public is OK)
    //         Making it private or package-private would be a compile error
    @Override
    public int calculate(int x) { return x * 3; }

    // Rule 4: Checked exceptions — can throw FEWER/NARROWER, never MORE/BROADER
    //   parent: throws IOException
    //   child:  throws FileNotFoundException   ← OK (narrower)
    //   child:  throws Exception               ← COMPILE ERROR (broader)

    // Rule 5: @Override — always use it; catches typos and wrong signatures at compile time
}
```

#### Covariant Return Type

```java
class AnimalFactory {
    public Animal create(String name) { return new Animal(name, 1, 1.0); }
}

class DogFactory extends AnimalFactory {
    @Override
    public Dog create(String name) {   // Dog IS-A Animal — valid covariant return
        return new Dog(name, 1, 10.0, "Mixed");
    }
}

// Benefit: no cast needed when using DogFactory
DogFactory factory = new DogFactory();
Dog d = factory.create("Rex"); // Dog directly — no (Dog) cast
```

#### Why @Override Matters

```java
class Base { public void process() { } }

class Child extends Base {
    // WITHOUT @Override: "procsss" is a NEW method — typo silent! Parent's process() still runs.
    public void procsss() { }

    // WITH @Override:
    @Override
    public void procsss() { } // COMPILE ERROR — catches the typo immediately
}
```

---

## 2.9 Polymorphism – Compile-Time and Runtime

### 📖 Definition

**Polymorphism** (many forms): a single method call can execute different code depending on the actual object type at runtime — or different methods depending on argument types at compile time.

---

### 🔍 Deep Technical Explanation

#### Compile-Time Polymorphism (Overloading — Static Binding)

```java
public class Calculator {
    // Same name, different parameters — compiler picks at COMPILE TIME
    public static double area(double radius)          { return Math.PI * radius * radius; }
    public static double area(double width, double h)  { return width * h; }
    public static double area(int side)               { return (double) side * side; }

    public static void main(String[] args) {
        System.out.println(area(5.0));      // → area(double): circle
        System.out.println(area(4.0, 6.0)); // → area(double,double): rectangle
        System.out.println(area(4));        // → area(int): square
    }
}
```

#### Runtime Polymorphism (Overriding — Dynamic Dispatch)

```java
public class PolymorphismPower {
    public static void main(String[] args) {
        // Upcasting: child objects in parent-type array
        Animal[] animals = {
            new Dog("Rex", 4, 25.0, "Labrador"),
            new Cat("Whiskers", 2, 4.0, true),
            new GoldenRetriever("Buddy", 3, 30.0)
        };

        // Same code — different behavior via dynamic dispatch
        for (Animal a : animals) {
            System.out.println(a.getName() + " says: " + a.makeSound());
            a.eat();
        }
        // Rex says: Woof!       / Labrador is eating.
        // Whiskers says: Meow!  / Whiskers is eating.
        // Buddy says: Woof Woof!/ Buddy is eating.
    }
}
```

#### The Critical Overloading vs Overriding Distinction

```java
void process(Animal a) { System.out.println("Animal version"); }
void process(Dog d)    { System.out.println("Dog version"); }

Animal a = new Dog("Rex", 3, 25.0, "Lab");

process(a);      // "Animal version" — overloading uses COMPILE-TIME declared type
a.makeSound();   // "Woof!" — overriding uses RUNTIME actual type
// Two different mechanisms. Often confused.
```

#### Polymorphism Eliminates instanceof Chains

```java
// ❌ BAD — violates Open/Closed Principle; add new animal type → modify this method
static void describeBad(Animal a) {
    if      (a instanceof Dog) System.out.println(((Dog)a).getBreed());
    else if (a instanceof Cat) System.out.println(((Cat)a).isIndoor());
}

// ✅ GOOD — new animal types integrate automatically; no modification needed
static void describeGood(Animal a) {
    System.out.println(a.getName() + ": " + a.makeSound()); // polymorphic dispatch
    a.eat();
}
```

---

### ❓ Interview Q&A

**Q1: Compile-time vs runtime polymorphism?**
> Compile-time (static binding): resolved by compiler from declared types — method overloading. Runtime (dynamic binding): resolved by JVM from actual object type at runtime — method overriding via vtable dispatch.

**Q2: How does JVM implement runtime polymorphism?**
> Each class has a vtable in Metaspace. On a virtual method call, the JVM reads the object's Class Pointer from the object header, looks up the method in the class's vtable, and jumps to the implementation. JIT often inlines monomorphic call sites, eliminating vtable overhead entirely.

**Q3: Are static methods polymorphic?**
> No. Static methods are statically bound — resolved at compile time by declared type. What appears to be "overriding" a static method is method hiding.

---

## 2.10 Abstraction – Abstract Classes vs Interfaces

### 📖 Definition

**Abstraction** hides complexity, exposing only essential behavior. It defines *what* an object does, not *how*.

---

### 🌍 Real-World Analogy

A TV remote: press "Volume Up" — you don't need to know if the TV uses IR, Bluetooth, or RF. Different TV brands implement the button differently, but you use them all identically. The remote is the abstract interface; each TV is a concrete implementation.

---

### 🔍 Deep Technical Explanation

#### Abstract Class

```java
public abstract class Shape {

    protected String color;

    // Constructors allowed — called via super() from concrete subclasses
    public Shape(String color) { this.color = color; }

    // ABSTRACT methods — declares WHAT, no HOW; concrete subclasses MUST implement
    public abstract double area();
    public abstract double perimeter();
    protected abstract void draw();

    // CONCRETE method — default behavior shared by all shapes
    public void display() {
        System.out.printf("%s [%s] | Area: %.2f | Perimeter: %.2f%n",
            getClass().getSimpleName(), color, area(), perimeter());
    }

    // TEMPLATE METHOD pattern: fixed algorithm skeleton; abstract steps filled by subclass
    public final void render() {
        display();  // concrete step
        draw();     // abstract step — filled by subclass
    }
}

public class Circle extends Shape {
    private double radius;

    public Circle(String color, double radius) {
        super(color); // call abstract parent's constructor
        this.radius = radius;
    }

    @Override public double area()      { return Math.PI * radius * radius; }
    @Override public double perimeter() { return 2 * Math.PI * radius; }
    @Override protected void draw()     { System.out.println("Drawing ○ r=" + radius); }
}

public class Rectangle extends Shape {
    private double width, height;

    public Rectangle(String color, double w, double h) {
        super(color); this.width = w; this.height = h;
    }

    @Override public double area()      { return width * height; }
    @Override public double perimeter() { return 2 * (width + height); }
    @Override protected void draw()     { System.out.println("Drawing □ " + width + "×" + height); }
}
```

#### Abstract Class vs Interface — Definitive Comparison

| Dimension | Abstract Class | Interface |
|-----------|---------------|-----------|
| Instantiation | ❌ | ❌ |
| Instance fields | ✅ | ❌ (only `static final`) |
| Constructor | ✅ | ❌ |
| Method types | Abstract + concrete | Abstract + default + static + private (Java 9+) |
| Multiple inheritance | ❌ (one parent only) | ✅ (implement multiple) |
| State | Can hold state | Stateless |
| Keyword | `extends` | `implements` |
| IS-A strength | Strong, semantic IS-A | Capability/role contract |
| Use when | Shared state + partial impl | Define a role/capability |
| Examples | `Animal`, `AbstractList` | `Runnable`, `Serializable`, `Comparable` |

**Decision rule:**
- Shared state (fields) + partial implementation → **Abstract class**
- Define a capability/role, potentially implemented by unrelated classes → **Interface**
- Both needed → Implement the interface; use abstract class for shared impl detail

---

### ❓ Interview Q&A

**Q1: Can an abstract class have a constructor? Can you instantiate it?**
> Yes, it can have constructors — called via `super()` from concrete subclasses. No, you cannot `new AbstractClass()` — compile error.

**Q2: When choose abstract class over interface?**
> Abstract class: shared state (fields), partial implementations, genuine IS-A hierarchy. Interface: capability contract, multiple implementations, class needs multiple roles simultaneously.

**Q3: What is the Template Method pattern and how does it use abstract classes?**
> The abstract class defines the algorithm skeleton in a concrete `final` method that calls abstract hook methods. Subclasses fill in the hooks. The order/structure is fixed by the parent; the specific steps vary per subclass.

---

## 2.11 Access Modifiers – All 4 Levels

### 📖 Definition

Access modifiers control visibility of classes, fields, methods, and constructors from different scopes.

---

### 🔍 Complete Reference

| Modifier | Same Class | Same Package | Subclass (diff pkg) | Anywhere |
|----------|-----------|--------------|---------------------|---------|
| `private` | ✅ | ❌ | ❌ | ❌ |
| (package) | ✅ | ✅ | ❌* | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

*Package-private is accessible in a subclass only if subclass is in the same package.

```java
// package com.example.core
public class AccessDemo {
    private   int pv = 1;   // only AccessDemo itself
    int           pk = 2;   // com.example.core package only
    protected int pt = 3;   // com.example.core + any subclass anywhere
    public    int pb = 4;   // everywhere
}

// package com.example.other
class Child extends AccessDemo {
    void access() {
        // pv = 10; // ❌ COMPILE ERROR: private
        // pk = 20; // ❌ COMPILE ERROR: different package (not subclass of parent's package access)
        pt = 30;    // ✅ protected: subclass access
        pb = 40;    // ✅ public: always accessible
    }
}

// Top-level class modifiers: only 'public' or package-private (no modifier)
// 'private' and 'protected' are invalid for top-level classes (valid for nested classes)
```

---

### 🎯 Best Practices

1. Default to `private` for all fields and helpers.
2. `protected` is a subclass API commitment — treat as part of your API.
3. `public` is a forever contract — think twice before exposing.
4. Package-private is underused but ideal for intra-module helpers.
5. Java 9+ modules: `public` in non-exported packages is still module-private.

---

## 2.12 The `final` Keyword

### 📖 Definition

`final` means "cannot be changed": variable cannot be reassigned, method cannot be overridden, class cannot be subclassed.

---

### 🔍 Deep Technical Explanation

```java
public class FinalKeyword {

    // FINAL INSTANCE FIELD — set exactly once (declaration or constructor)
    private final int id;
    private final String category = "STANDARD"; // assigned at declaration

    // COMPILE-TIME CONSTANT (primitive/String, static final) — inlined by compiler
    public static final int    MAX_RETRIES = 3;       // bytecode: literal 3, no field access
    public static final String APP_VERSION = "1.0.0"; // inlined at call sites

    // RUNTIME CONSTANT — reference is final; object contents can still change!
    public static final java.util.List<String> VALID_STATUSES;
    static {
        java.util.List<String> tmp = new java.util.ArrayList<>();
        tmp.add("ACTIVE"); tmp.add("INACTIVE");
        VALID_STATUSES = java.util.Collections.unmodifiableList(tmp);
        // VALID_STATUSES = new ArrayList<>(); // ❌ COMPILE ERROR: reassigning final reference
        // VALID_STATUSES.add("DELETED");      // ❌ RUNTIME ERROR: unmodifiable list
        // Without unmodifiable: VALID_STATUSES.add() would succeed! final ≠ immutable object
    }

    public FinalKeyword(int id) {
        this.id = id;
        // this.id = 99; // ❌ COMPILE ERROR: already assigned
    }

    // FINAL METHOD — cannot be overridden; protects critical algorithm
    public final double calculateTax(double amount) {
        return amount * 0.20; // compliance rule — subclasses must not change this
    }

    // Effectively final local variable — referenced in lambda
    public void process(String input) {
        final int length = input.trim().length(); // explicitly final
        String suffix = "!";                      // effectively final (never reassigned)
        java.util.function.Supplier<String> fn = () -> input + suffix + length;
        // input = "other"; // would make it non-effectively-final — compile error in lambda
        System.out.println(fn.get());
    }
}

// FINAL CLASS — cannot be subclassed (e.g., String, Integer, Math)
public final class ImmutablePoint {
    private final int x, y;
    public ImmutablePoint(int x, int y) { this.x = x; this.y = y; }
    public int getX() { return x; } public int getY() { return y; }
    // No setters. Immutable by design.
}
// class ExtendedPoint extends ImmutablePoint { } // ❌ COMPILE ERROR
```

#### Why String Is Final

1. **Security:** Subclasses could override `equals()`, breaking ClassLoader security checks.
2. **String Pool safety:** Mutable subclasses would corrupt the interned string pool.
3. **Thread safety:** Immutability → no synchronization needed.
4. **Performance:** JVM can freely inline, cache, and optimize string operations.

---

### ⚠️ Common Mistakes

1. **`final` does not make objects immutable:** `final List<String> list` — reference is final; `list.add("x")` still works.
2. **Local variables in lambdas must be effectively final:** Reassigning a captured local after capture → compile error.

---

## 2.13 The `instanceof` Operator – Usage and Pattern Matching

### 📖 Definition

`instanceof` tests whether an object is an instance of a specified type at runtime. Returns `false` for `null` (never throws NPE).

---

### 🔍 Deep Technical Explanation

```java
public class InstanceofDemo {

    // CLASSIC — test then cast (two separate operations; verbose)
    static void classicStyle(Animal a) {
        if (a instanceof Dog) {
            Dog dog = (Dog) a;
            System.out.println("Dog: " + dog.getBreed());
        } else if (a instanceof Cat) {
            Cat cat = (Cat) a;
            System.out.println("Cat indoor: " + cat.isIndoor());
        }
    }

    // PATTERN MATCHING (Java 16+) — test + bind + scope in one operation
    static void patternStyle(Animal a) {
        if (a instanceof Dog dog) {         // 'dog' typed as Dog; scoped to this if-block
            System.out.println(dog.getBreed()); // no cast needed
        } else if (a instanceof Cat cat) {
            System.out.println(cat.isIndoor());
        }
        // 'dog' and 'cat' are NOT in scope here
    }

    // PATTERN WITH LOGICAL CONDITIONS
    static void withCondition(Object obj) {
        if (obj instanceof String s && s.length() > 5) { // bind + guard in one line
            System.out.println("Long string: " + s.toUpperCase());
        }

        // Negated pattern: 's' in scope in ELSE (where obj IS a String)
        if (!(obj instanceof String s)) {
            System.out.println("Not a string");
        } else {
            System.out.println("String: " + s);
        }
    }

    // NULL SAFETY — always safe; never NPE
    static void nullCheck() {
        Object obj = null;
        System.out.println(obj instanceof String); // false — no NPE
    }

    // SWITCH PATTERN MATCHING (Java 21 — finalized)
    static String describe(Object obj) {
        return switch (obj) {
            case Integer i          -> "Integer: " + i;
            case String  s          -> "String length " + s.length();
            case Dog     d          -> "Dog breed: " + d.getBreed();
            case null               -> "null";
            default                 -> "Unknown: " + obj.getClass().getSimpleName();
        };
    }

    public static void main(String[] args) {
        Animal dog = new Dog("Rex", 4, 25.0, "Labrador");
        Animal cat = new Cat("Whiskers", 2, 4.0, true);

        classicStyle(dog);
        patternStyle(dog);
        patternStyle(cat);
        withCondition("Hello World");
        nullCheck();
        System.out.println(describe(42));
        System.out.println(describe("Hi"));
    }
}
```

---

### ⚠️ Common Mistakes

1. **Frequent instanceof chains → missing polymorphism.** Extract a virtual method instead.
2. **Casting without instanceof:** `(Dog) animal` throws `ClassCastException` if not a Dog.
3. **Testing wrong level:** Know your type hierarchy.

---

### 🔄 Java Version Evolution

| Version | Change |
|---------|--------|
| Java 1.0 | `instanceof` operator |
| Java 16  | Pattern matching for `instanceof` (finalized) |
| Java 21  | Pattern matching for `switch` (finalized) — covered in Part 9 |

---

*End of PART 2 – CORE OOP CONCEPTS*

*Type **continue** to proceed to PART 3 – INTERFACES & ABSTRACT CLASSES (Deep Dive).*

---

# PART 3 – INTERFACES & ABSTRACTION (ADVANCED)

> Interfaces are the backbone of large-scale Java design. Every great framework — Spring, Hibernate, JDK itself — is built on carefully designed interfaces. This part covers everything: from how the JVM handles interface method dispatch, to sealed interfaces in Java 17, to the subtle conflict-resolution rules when a class inherits the same default method from two interfaces.

---

## 3.1 Interface Fundamentals and Internal Mechanics

### 📖 Definition

An **interface** is a reference type in Java that defines a contract — a set of abstract method signatures (and since Java 8, default/static methods) that implementing classes must fulfil. An interface expresses *what* a type can do, without dictating *how* it does it. Unlike a class, an interface cannot be instantiated directly.

---

### 💡 Why It Exists

Interfaces solve three fundamental problems:

1. **Multiple behavioral contracts:** A class can only `extend` one class, but it can `implement` many interfaces — giving Java a safe, unambiguous form of multiple inheritance.
2. **Decoupling:** Code depends on the interface, not the implementation. You can swap `ArrayList` for `LinkedList` everywhere a `List` is expected — no callers change.
3. **Polymorphism across unrelated hierarchies:** `Serializable`, `Comparable`, `Runnable` — unrelated classes from different hierarchies all implement these. No common ancestor class is needed.

---

### 🌍 Real-World Analogy

An interface is like a **professional certification**. A "Certified Java Developer" certification defines what you must be able to do (write OOP code, use collections, handle exceptions). It doesn't say how you learned it or what your background is. A developer from any university, any country, any prior experience can hold this certification. The employer (the calling code) simply requires the certification (the interface) — they don't care about the holder's full biography (the concrete class).

---

### 🔍 Deep Technical Explanation

#### Interface Compilation and JVM Representation

When you write an interface, `javac` compiles it to a `.class` file just like a class — with the `ACC_INTERFACE` flag set in the `access_flags` field. The JVM represents interfaces in Metaspace alongside class metadata.

**Method dispatch for interfaces** uses the `invokeinterface` JVM bytecode instruction — distinct from `invokevirtual` used for class method calls. `invokeinterface` is slightly more expensive historically because the JVM cannot use a simple vtable offset (an object may implement many interfaces with overlapping method names). Modern JIT compilers use **inline caches** to optimize it to near-`invokevirtual` performance for monomorphic call sites.

```
Bytecode comparison:
  Class method call:      invokevirtual  → lookup in object's vtable (fast, fixed offset)
  Interface method call:  invokeinterface → lookup via itable (interface table) in class metadata
```

Every class that implements an interface maintains an **itable** (interface method table) alongside its vtable. The itable maps each interface's methods to the implementing class's actual method addresses.

#### Interface Syntax — Complete

```java
// File: Vehicle.java
// An interface is implicitly: abstract (even without the keyword)
// All fields are implicitly: public static final
// Abstract methods are implicitly: public abstract
public interface Vehicle {

    // CONSTANT — implicitly public static final
    // Convention: SCREAMING_SNAKE_CASE (same as static final in classes)
    int MAX_SPEED_KMH = 300;  // compiler treats as: public static final int MAX_SPEED_KMH = 300;

    // ABSTRACT METHOD — implicitly public abstract
    // Every implementing class MUST provide a body
    String getBrand();          // public abstract String getBrand();
    int    getCurrentSpeed();   // public abstract int getCurrentSpeed();

    // ABSTRACT METHOD — can declare checked exceptions
    void startEngine() throws Exception;

    // DEFAULT METHOD (Java 8+) — has a body; implementing class may or may not override
    default void honk() {
        System.out.println(getBrand() + ": Beep beep!");
        // Can call other interface methods (abstract or default)
    }

    // STATIC METHOD (Java 8+) — belongs to the interface; NOT inherited by implementing class
    static Vehicle createElectric(String brand) {
        return new ElectricCar(brand); // factory method
    }

    // PRIVATE METHOD (Java 9+) — shared helper for default/static methods
    private void logAction(String action) {
        System.out.println("[" + getClass().getSimpleName() + "] " + action);
    }

    // PRIVATE STATIC METHOD (Java 9+)
    private static void validateSpeed(int speed) {
        if (speed < 0 || speed > MAX_SPEED_KMH)
            throw new IllegalArgumentException("Speed out of range: " + speed);
    }
}
```

#### Implementing an Interface

```java
// A class implements an interface using the 'implements' keyword
// It MUST provide bodies for ALL abstract methods
// (or declare itself abstract, leaving some unimplemented)
public class ElectricCar implements Vehicle {

    private final String brand;
    private int speed;
    private int batteryLevel;

    public ElectricCar(String brand) {
        this.brand        = brand;
        this.speed        = 0;
        this.batteryLevel = 100;
    }

    // MUST implement all abstract methods from Vehicle
    @Override
    public String getBrand() { return brand; }

    @Override
    public int getCurrentSpeed() { return speed; }

    @Override
    public void startEngine() {
        System.out.println(brand + " electric motor activated silently.");
    }

    // honk() has a default — no override required, but allowed
    @Override
    public void honk() {
        System.out.println(brand + ": Silent but present! (Electric honk)");
        // override adds electric-car-specific behavior
    }

    public void accelerate(int amount) {
        if (batteryLevel < 10) {
            System.out.println("Battery critical — cannot accelerate");
            return;
        }
        speed = Math.min(speed + amount, Vehicle.MAX_SPEED_KMH); // access interface constant
        batteryLevel -= (amount / 5);
        System.out.printf("%s: Speed=%d km/h, Battery=%d%%%n", brand, speed, batteryLevel);
    }
}
```

#### Interface as a Type — Polymorphism

```java
public class InterfacePolymorphismDemo {
    public static void main(String[] args) {

        // Interface type on the left — implementation type on the right
        // The variable 'v' can hold ANY Vehicle implementation
        Vehicle v = new ElectricCar("Tesla");

        v.getBrand();       // ✅ — declared in Vehicle
        v.startEngine();    // ✅ — declared in Vehicle
        v.honk();           // ✅ — default in Vehicle (overridden in ElectricCar)

        // v.accelerate(50); // ❌ COMPILE ERROR — 'accelerate' not in Vehicle interface
        // Must cast to access ElectricCar-specific methods:
        if (v instanceof ElectricCar ec) {
            ec.accelerate(50); // Java 16+ pattern matching — no explicit cast
        }

        // Static method — called on interface, NOT on instance
        Vehicle electric = Vehicle.createElectric("Rivian"); // ✅
        // v.createElectric("X"); // technically works but misleading — prefer interface name

        // Interface constant
        System.out.println("Max speed: " + Vehicle.MAX_SPEED_KMH); // 300
        // ElectricCar.MAX_SPEED_KMH — also works (inherited as public static final)
    }
}
```

---

### ⚠️ Common Mistakes

1. **Instantiating an interface directly:** `new Vehicle()` — compile error. Interfaces are contracts, not blueprints with construction logic.
2. **Adding instance fields to interfaces:** Fields in interfaces are always `public static final` — never instance state. Attempting `private int speed` is a compile error (no `private` on interface fields before Java 9, and even then only for methods).
3. **Forgetting to implement all abstract methods:** If any abstract method is unimplemented, the class must be declared `abstract`. Forgetting causes a compile error.
4. **Calling a static interface method via instance:** `vehicle.createElectric(...)` — works but misleading. Always use `Vehicle.createElectric(...)`.
5. **Assuming interface constants are flexible:** Interface constants are `public static final` — they are compile-time constants and cannot be changed. Don't put configuration values in interfaces.

---

### 🔄 Java Version Evolution

| Version | Change |
|---------|--------|
| Java 7 and before | Interfaces: only `public abstract` methods + `public static final` constants |
| Java 8 | `default` methods, `static` methods in interfaces |
| Java 9 | `private` methods, `private static` methods in interfaces |
| Java 11 | No interface changes; interface-heavy APIs continue evolving |
| Java 17 | `sealed` interfaces — restrict which classes/interfaces may implement |
| Java 21 | Pattern matching for `switch` works seamlessly with sealed interface hierarchies |

---

### 🎯 Best Practices

1. **Name interfaces after capabilities, not things:** `Runnable`, `Comparable`, `Serializable` — not `Runner`, `Thing`. The `-able` suffix signals a capability contract.
2. **Keep interfaces small and focused** (Interface Segregation Principle): One interface = one responsibility. A `Flyable` interface is better than `FlyingSwimmingRunning`.
3. **Depend on interfaces, not implementations:** `List<String> names = new ArrayList<>()` not `ArrayList<String> names = new ArrayList<>()` — makes swapping implementations trivial.
4. **Don't add methods to published interfaces without a migration plan:** Every new abstract method breaks all existing implementations. Use `default` methods for backwards-compatible additions.

---

### ❓ Interview Q&A

**Q1: How does the JVM dispatch interface method calls differently from class method calls?**
> Class method calls use `invokevirtual` which looks up the method in the object's vtable (a fixed-offset table — O(1)). Interface method calls use `invokeinterface` which searches the implementing class's itable (interface table), since an object may implement many interfaces and the method position varies per class. Modern JVMs and JIT compilers use inline caches to make this equally fast for monomorphic call sites.

**Q2: Can an interface extend another interface? Can it extend multiple interfaces?**
> Yes to both. `interface FastVehicle extends Vehicle, Comparable<FastVehicle>` — an interface can extend multiple interfaces using `extends` (not `implements`). The resulting interface's contract is the union of all parent interface contracts.

**Q3: What is the difference between an abstract method and a default method in an interface?**
> An abstract method declares a contract that every implementing class must fulfil — no body provided. A default method provides a body that implementing classes inherit automatically; they may override it but are not required to. Default methods were added in Java 8 to allow adding new methods to existing interfaces without breaking all existing implementations.

---

## 3.2 Default Methods (Java 8)

### 📖 Definition

A **default method** is an interface method with a concrete body, marked with the `default` keyword. Implementing classes inherit this behavior automatically and may override it. Introduced in Java 8 to allow interface evolution without breaking existing implementations.

---

### 💡 Why It Exists

Before Java 8, adding any new abstract method to a published interface was a **breaking change** — every class implementing that interface had to be updated. This made evolving Java's own APIs (like `Collection`, `List`, `Map`) extremely painful.

Default methods solve this: `Collection.stream()`, `Map.forEach()`, `List.sort()` — all added in Java 8 as `default` methods — without a single existing `List` or `Map` implementation needing to change.

---

### 🌍 Real-World Analogy

Think of default methods as **firmware updates** on a device. Your existing devices (implementing classes) get new functionality (default methods) automatically with the update. Manufacturers who want a custom behavior can override the firmware. Those who don't want to bother get sensible defaults without any work.

---

### 🔍 Deep Technical Explanation

#### Default Method — Full Example

```java
public interface Logger {

    // Abstract: implementing class decides WHERE to log
    void log(String message);

    // Default: HOW to format is decided here; subclasses get this for free
    default void logInfo(String message) {
        log("[INFO]  " + java.time.LocalDateTime.now() + " | " + message);
    }

    default void logWarning(String message) {
        log("[WARN]  " + java.time.LocalDateTime.now() + " | " + message);
    }

    default void logError(String message) {
        log("[ERROR] " + java.time.LocalDateTime.now() + " | " + message);
    }

    // Default with more complex behavior
    default void logWithSeparator(String message) {
        String separator = "─".repeat(50);
        log(separator);
        log(message);
        log(separator);
    }
}

// Implementation 1: logs to console
public class ConsoleLogger implements Logger {

    @Override
    public void log(String message) {
        System.out.println(message); // only abstract method needs implementing
        // logInfo, logWarning, logError inherited for free
    }
}

// Implementation 2: logs to file — overrides some defaults
public class FileLogger implements Logger {

    private final String filePath;

    public FileLogger(String filePath) { this.filePath = filePath; }

    @Override
    public void log(String message) {
        try (java.io.FileWriter fw = new java.io.FileWriter(filePath, true)) {
            fw.write(message + System.lineSeparator());
        } catch (java.io.IOException e) {
            System.err.println("FileLogger error: " + e.getMessage());
        }
    }

    // Override logError to ALSO print to stderr (additional behavior)
    @Override
    public void logError(String message) {
        System.err.println("CRITICAL: " + message); // extra: stderr alert
        Logger.super.logError(message);              // THEN call default to log to file
        // Logger.super.logError() syntax — required when calling overridden default
    }
}
```

#### Before vs After: The Java 8 Collection Evolution

```java
// BEFORE Java 8 (Java 7 and earlier):
// Adding List.sort() was IMPOSSIBLE without breaking all existing List implementations.
// Every ArrayList, LinkedList, custom List would need a new sort() method.

// HOW Java 8 DID IT — List.java source (conceptually):
public interface List<E> extends Collection<E> {

    // ... existing abstract methods unchanged ...

    // NEW in Java 8 — added as default to avoid breaking changes
    default void sort(java.util.Comparator<? super E> c) {
        Object[] a = this.toArray();          // use toArray — already in the interface
        java.util.Arrays.sort(a, (Comparator) c);
        java.util.ListIterator<E> i = this.listIterator(); // use listIterator
        for (Object e : a) {
            i.next();
            i.set((E) e);
        }
    }

    // Another new Java 8 default:
    default void replaceAll(java.util.function.UnaryOperator<E> operator) {
        java.util.Objects.requireNonNull(operator);
        final java.util.ListIterator<E> li = this.listIterator();
        while (li.hasNext()) {
            li.set(operator.apply(li.next()));
        }
    }
}

// Result: ALL existing List implementations (ArrayList, LinkedList, Vector, custom lists)
// automatically gained sort() and replaceAll() — ZERO code changes in implementing classes.
```

#### Calling a Specific Interface's Default from an Override

```java
interface A {
    default void greet() { System.out.println("Hello from A"); }
}

interface B extends A {
    @Override
    default void greet() { System.out.println("Hello from B"); }
}

class C implements B {
    @Override
    public void greet() {
        B.super.greet();  // Call B's default — syntax: InterfaceName.super.methodName()
        A.super.greet();  // Call A's default directly — bypasses B's override
        System.out.println("Hello from C");
    }
}
```

---

### ⚠️ Common Mistakes

1. **Overusing default methods for business logic:** Default methods are for interface evolution and shared utility — not for core business behavior that varies per implementation.
2. **State in default methods:** Default methods have no access to instance state (no fields). They can only call other interface methods. Trying to maintain state leads to convoluted designs.
3. **Forgetting `InterfaceName.super.method()` syntax:** When overriding a default and wanting to call the original, `super.method()` alone is ambiguous if multiple interfaces have it. Must use `Logger.super.logError(message)`.

---

### 🎯 Best Practices

1. Use default methods for **optional behavior extension** — things that make sense generically but that specific implementations may want to customize.
2. Default methods should delegate to abstract methods in the interface — not contain standalone logic. This keeps the contract cohesive.
3. **Document** which methods are intended to be overridden vs which are truly default (terminal implementations). Use Javadoc `@implSpec` to describe the default behavior.

---

### ❓ Interview Q&A

**Q1: Why were default methods added in Java 8?**
> To allow backward-compatible evolution of existing interfaces. Before Java 8, every new method in an interface broke all existing implementations. Java 8 needed to add `stream()`, `forEach()`, `sort()`, etc. to `Collection`/`List`/`Map` — impossible without default methods. With default methods, all existing implementations inherited the new behavior without any code changes.

**Q2: Can a default method access instance fields of the implementing class?**
> No. A default method is defined in the interface and has no knowledge of the implementing class's instance fields. It can only call other methods declared in the same interface (abstract or default). If it needs per-instance state, that state must be accessed via an abstract method in the interface (which the implementing class provides).

**Q3: How do you call a specific interface's default method when overriding it?**
> Use `InterfaceName.super.methodName()` syntax. Example: `Logger.super.logError(message)`. This explicitly disambiguates which interface's default to call — required when a class implements multiple interfaces with the same default method.

---

## 3.3 Static Methods in Interfaces (Java 8)

### 📖 Definition

A **static method in an interface** is a method with a body that belongs to the interface itself — not to implementing classes. It is invoked on the interface name directly (not on instances or implementing classes). Introduced in Java 8.

---

### 💡 Why It Exists

Before Java 8, utility methods related to an interface had to live in a separate companion utility class (`Collections` for `Collection`, `Arrays` for `Array`, `Paths` for `Path`). This was an awkward separation. Static interface methods allow utility and factory behavior to live with the interface they serve.

---

### 🔍 Deep Technical Explanation

```java
public interface Validator<T> {

    // ABSTRACT: implementing class defines validation logic
    boolean validate(T value);

    default String validateWithMessage(T value, String fieldName) {
        if (validate(value)) return null; // null = no error
        return fieldName + " is invalid: " + value;
    }

    // STATIC: utility/factory methods — belong to the interface, NOT implementing classes
    // Called as: Validator.nonNull(), Validator.minLength()

    // Factory: creates a non-null validator
    static <T> Validator<T> nonNull() {
        return value -> value != null; // lambda implementing the interface (covered in 3.5)
    }

    // Factory: creates a string length validator
    static Validator<String> minLength(int min) {
        return value -> value != null && value.length() >= min;
    }

    // Factory: creates a numeric range validator
    static Validator<Integer> inRange(int min, int max) {
        return value -> value != null && value >= min && value <= max;
    }

    // Combinator: chains two validators (AND logic)
    static <T> Validator<T> and(Validator<T> first, Validator<T> second) {
        return value -> first.validate(value) && second.validate(value);
    }

    // Combinator: chains two validators (OR logic)
    static <T> Validator<T> or(Validator<T> first, Validator<T> second) {
        return value -> first.validate(value) || second.validate(value);
    }
}

// Usage — interface-owned utilities, no separate companion class needed
public class StaticInterfaceMethodDemo {
    public static void main(String[] args) {

        // Use static factory methods from the interface directly
        Validator<String> notBlank = Validator.and(
            Validator.nonNull(),
            Validator.minLength(1)
        );

        Validator<Integer> validAge = Validator.inRange(0, 150);

        System.out.println(notBlank.validate("Alice"));   // true
        System.out.println(notBlank.validate(""));        // false
        System.out.println(notBlank.validate(null));      // false

        System.out.println(validAge.validate(25));        // true
        System.out.println(validAge.validate(-5));        // false
        System.out.println(validAge.validate(200));       // false

        // Static method NOT inherited — this is by design
        // String x = notBlank.minLength(3); // COMPILE ERROR — static not inherited
        // Must use: Validator.minLength(3)
    }
}
```

#### Why Static Interface Methods Are NOT Inherited

This is a deliberate JVM design decision. If static methods were inherited, implementing classes would inherit them and you would call `MyClass.staticInterfaceMethod()` — creating the illusion that `MyClass` owns this method. By not inheriting, the JVM keeps static interface methods as pure utilities of the interface, not part of the implementing class's API.

---

### ⚠️ Common Mistakes

1. **Calling static interface method via instance:** `validator.nonNull()` — works in some compilers but is misleading and confusing. Always use `Validator.nonNull()`.
2. **Expecting subinterfaces to inherit static methods:** Static methods in interfaces are NOT inherited by sub-interfaces or implementing classes. Each interface owns its statics.

---

## 3.4 Private Methods in Interfaces (Java 9)

### 📖 Definition

**Private methods in interfaces** (Java 9+) are methods with the `private` modifier that are only accessible within the interface itself. They serve as shared internal helpers for `default` and `static` methods, eliminating code duplication within the interface.

---

### 💡 Why It Exists

Once Java 8 added default and static methods, it became possible for multiple default methods to share logic. Before Java 9, the only options were to duplicate that logic or expose it in a `default` method (making it part of the public API unintentionally). Private methods solve this cleanly.

---

### 🔍 Deep Technical Explanation

```java
public interface AuditedRepository<T, ID> {

    // Abstract: must be implemented
    T findById(ID id);
    void save(T entity);
    void delete(ID id);

    // Default public methods — part of the API
    default T findByIdAudited(ID id) {
        logAccess("READ", id.toString());    // private helper
        T result = findById(id);
        logResult("READ", result != null);
        return result;
    }

    default void saveAudited(T entity) {
        logAccess("WRITE", entity.toString()); // same private helper — no duplication
        save(entity);
        logResult("WRITE", true);
    }

    default void deleteAudited(ID id) {
        logAccess("DELETE", id.toString());    // same private helper
        delete(id);
        logResult("DELETE", true);
    }

    // PRIVATE INSTANCE METHOD (Java 9+) — shared helper for default methods
    // NOT accessible outside the interface; NOT inherited by implementing classes
    private void logAccess(String operation, String target) {
        System.out.printf("[AUDIT] %s | Op: %-6s | Target: %s%n",
            java.time.Instant.now(), operation, target);
    }

    private void logResult(String operation, boolean success) {
        System.out.printf("[AUDIT] %s | Op: %-6s | Result: %s%n",
            java.time.Instant.now(), operation, success ? "SUCCESS" : "FAILURE");
    }

    // PRIVATE STATIC METHOD (Java 9+) — shared helper for static methods
    private static String formatTimestamp() {
        return java.time.LocalDateTime.now()
            .format(java.time.format.DateTimeFormatter.ISO_LOCAL_DATE_TIME);
    }

    // Static public method using private static helper
    static String createAuditHeader(String repositoryName) {
        return "=== " + repositoryName + " Audit Log | Started: " + formatTimestamp() + " ===";
        // formatTimestamp() is private static — not exposed in the API
    }
}

// Implementing class — only needs to implement abstract methods
public class UserRepository implements AuditedRepository<String, Integer> {

    private final java.util.Map<Integer, String> store = new java.util.HashMap<>();

    @Override
    public String findById(Integer id) { return store.get(id); }

    @Override
    public void save(String entity) { store.put(store.size() + 1, entity); }

    @Override
    public void delete(Integer id) { store.remove(id); }

    // findByIdAudited, saveAudited, deleteAudited — inherited as default methods
    // logAccess, logResult — private in interface; NOT accessible here; NOT inherited
}

public class PrivateInterfaceMethodDemo {
    public static void main(String[] args) {
        System.out.println(AuditedRepository.createAuditHeader("UserRepository"));

        AuditedRepository<String, Integer> repo = new UserRepository();
        repo.saveAudited("Alice");
        repo.saveAudited("Bob");
        repo.findByIdAudited(1);
        repo.deleteAudited(2);
    }
}
```

---

### ⚠️ Common Mistakes

1. **Trying to call private interface methods from implementing class:** Compile error — `private` means private to the interface. The implementing class has no access.
2. **Confusing `private` instance and `private static`:** Private instance methods can call other instance methods (abstract/default). Private static methods can only call other static methods in the interface.

---

## 3.5 Functional Interfaces (Java 8)

### 📖 Definition

A **functional interface** is an interface that has **exactly one abstract method** (SAM — Single Abstract Method). It may have any number of `default`, `static`, or `private` methods. Functional interfaces are the target types for **lambda expressions** and **method references** in Java 8+.

---

### 💡 Why It Exists

Lambda expressions in Java 8 had to integrate with Java's existing type system without breaking anything. Rather than creating a new "function type" syntax, the Java designers leveraged existing interfaces — a lambda expression is syntactic sugar for creating an instance of a functional interface's anonymous implementation.

---

### 🌍 Real-World Analogy

A functional interface is like a **job role posting** that asks for exactly one skill: "Wanted: someone who can sort items." Any candidate who can sort — whether they sort by bubble sort, merge sort, or quick sort — fits the role. The `Comparator<T>` functional interface asks for exactly one skill: compare two items. Any lambda that does that qualifies.

---

### 🔍 Deep Technical Explanation

#### The `@FunctionalInterface` Annotation

```java
// @FunctionalInterface is optional but strongly recommended
// It causes the compiler to verify there is EXACTLY one abstract method
// If you accidentally add a second abstract method → compile error
@FunctionalInterface
public interface Transformer<T, R> {
    R transform(T input); // ONE abstract method — the SAM

    // default and static methods are fine — don't count toward SAM
    default Transformer<T, R> andThen(java.util.function.Consumer<R> after) {
        return input -> {
            R result = this.transform(input);
            after.accept(result);
            return result;
        };
    }

    static <T> Transformer<T, T> identity() {
        return input -> input;
    }
}

// Lambda expression is a concise implementation of a functional interface:
Transformer<String, Integer> lengthGetter = input -> input.length();
// Equivalent verbose form:
Transformer<String, Integer> verbose = new Transformer<String, Integer>() {
    @Override
    public Integer transform(String input) { return input.length(); }
};
```

#### Built-in Functional Interfaces — Complete Reference

Java 8 added `java.util.function` with 43 functional interfaces. The core ones:

```java
import java.util.function.*;

public class FunctionalInterfacesDemo {
    public static void main(String[] args) {

        // ── Function<T, R> — takes T, returns R ─────────────────────────
        Function<String, Integer> strLength = s -> s.length();
        System.out.println(strLength.apply("Hello")); // 5

        // Function composition: f.andThen(g) = g(f(x))
        Function<Integer, String> intToStr = n -> "Number: " + n;
        Function<String, String> lengthThenStr = strLength.andThen(intToStr);
        System.out.println(lengthThenStr.apply("Hello")); // "Number: 5"

        // ── BiFunction<T, U, R> — takes T and U, returns R ──────────────
        BiFunction<String, Integer, String> repeat = (s, n) -> s.repeat(n);
        System.out.println(repeat.apply("Ha", 3)); // "HaHaHa"

        // ── Predicate<T> — takes T, returns boolean ─────────────────────
        Predicate<String> isLong    = s -> s.length() > 5;
        Predicate<String> startsWithA = s -> s.startsWith("A");

        System.out.println(isLong.test("Hello World")); // true
        System.out.println(isLong.test("Hi"));          // false

        // Predicate composition
        Predicate<String> longAndStartsA = isLong.and(startsWithA);
        Predicate<String> longOrStartsA  = isLong.or(startsWithA);
        Predicate<String> notLong        = isLong.negate();

        System.out.println(longAndStartsA.test("Algorithm")); // true (len>5 AND starts with A)
        System.out.println(longAndStartsA.test("Hi"));        // false

        // ── Consumer<T> — takes T, returns nothing ───────────────────────
        Consumer<String> printer = s -> System.out.println(">> " + s);
        printer.accept("Hello"); // >> Hello

        // Consumer chaining: first.andThen(second) — both run in sequence
        Consumer<String> upperPrinter  = s -> System.out.println(s.toUpperCase());
        Consumer<String> doublePrinter = printer.andThen(upperPrinter);
        doublePrinter.accept("test"); // >> test  \n  TEST

        // ── Supplier<T> — takes nothing, returns T ───────────────────────
        Supplier<String> greeting = () -> "Hello, World!";
        System.out.println(greeting.get()); // "Hello, World!"

        Supplier<java.util.List<String>> listFactory = java.util.ArrayList::new;
        java.util.List<String> list = listFactory.get(); // creates new ArrayList

        // ── UnaryOperator<T> — extends Function<T,T>: takes T, returns T ──
        UnaryOperator<String> shout = s -> s.toUpperCase() + "!";
        System.out.println(shout.apply("hello")); // "HELLO!"

        // ── BinaryOperator<T> — extends BiFunction<T,T,T>: two T → T ─────
        BinaryOperator<Integer> multiply = (a, b) -> a * b;
        System.out.println(multiply.apply(6, 7)); // 42

        // ── Primitive specializations (avoid boxing overhead) ────────────
        IntFunction<String>    intToString = n -> "Int: " + n;
        ToIntFunction<String>  toLength    = String::length;
        IntPredicate           isPositive  = n -> n > 0;
        IntSupplier            randomInt   = () -> (int)(Math.random() * 100);
        IntConsumer            printInt    = n -> System.out.println("Int: " + n);
        IntUnaryOperator       doubler     = n -> n * 2;
        IntBinaryOperator      adder       = Integer::sum;

        System.out.println(toLength.applyAsInt("Hello"));  // 5
        System.out.println(isPositive.test(42));            // true
        printInt.accept(doubler.applyAsInt(21));            // Int: 42
        System.out.println(adder.applyAsInt(3, 4));         // 7
    }
}
```

#### Custom Functional Interface — Real-World Example

```java
// Domain-specific functional interface for payment processing
@FunctionalInterface
public interface PaymentProcessor {
    boolean process(String accountId, double amount);

    // Default method — logging wrapper around the SAM
    default PaymentProcessor withLogging() {
        return (accountId, amount) -> {
            System.out.printf("[PAYMENT] Processing $%.2f for account %s%n", amount, accountId);
            boolean result = this.process(accountId, amount);
            System.out.printf("[PAYMENT] Result: %s%n", result ? "SUCCESS" : "FAILURE");
            return result;
        };
    }

    // Default method — retry wrapper
    default PaymentProcessor withRetry(int maxRetries) {
        return (accountId, amount) -> {
            for (int attempt = 1; attempt <= maxRetries; attempt++) {
                if (this.process(accountId, amount)) return true;
                System.out.printf("[PAYMENT] Attempt %d failed. Retrying...%n", attempt);
            }
            return false;
        };
    }
}

public class PaymentDemo {
    public static void main(String[] args) {
        // Lambda implementation of PaymentProcessor
        PaymentProcessor stripeProcessor = (accountId, amount) -> {
            System.out.printf("[Stripe] Charging %s: $%.2f%n", accountId, amount);
            return amount <= 10000; // mock: fails if amount > $10,000
        };

        // Compose with wrappers using default methods
        PaymentProcessor safeStripe = stripeProcessor
            .withLogging()
            .withRetry(3);

        safeStripe.process("ACC-001", 250.00);
        safeStripe.process("ACC-002", 15000.00);
    }
}
```

---

### ⚠️ Common Mistakes

1. **Forgetting `@FunctionalInterface`:** Without it, accidentally adding a second abstract method makes the interface non-functional but compiles without warning — lambdas targeting it silently stop working.
2. **Overloading with functional interfaces:** `process(Runnable r)` and `process(Callable<T> c)` — calling `process(() -> ...)` is ambiguous. The compiler cannot determine which overload to use.
3. **Checked exceptions in lambdas:** `Function<String, Integer>` cannot throw checked exceptions. If your lambda throws `IOException`, you must catch it inside the lambda or use a custom functional interface that declares `throws`.

```java
@FunctionalInterface
public interface ThrowingFunction<T, R, E extends Exception> {
    R apply(T input) throws E;  // allows checked exceptions
}
```

---

### 🔄 Java Version Evolution

| Version | Change |
|---------|--------|
| Java 7 | No lambdas; anonymous inner classes only |
| Java 8 | `@FunctionalInterface`, `java.util.function.*` package (43 interfaces), lambda support |
| Java 9 | `Predicate.not()` static method added |
| Java 11 | No functional interface changes |

---

### 🎯 Best Practices

1. **Always annotate with `@FunctionalInterface`** — makes intent explicit and provides compile-time safety.
2. **Prefer built-in functional interfaces** from `java.util.function` over creating custom ones when the signature matches. `Function<String, Integer>` is universally understood.
3. **Create custom functional interfaces** when you need descriptive names that document intent (`PaymentProcessor` vs `BiFunction<String, Double, Boolean>`) or when you need checked exception support.
4. **Use primitive specializations** (`IntFunction`, `ToLongFunction`, etc.) for performance-critical paths — they avoid autoboxing overhead.

---

### ❓ Interview Q&A

**Q1: What is a functional interface? Can it have more than one method?**
> A functional interface has exactly one abstract method (SAM). It may have any number of `default`, `static`, and `private` methods. The presence of `@FunctionalInterface` triggers a compile-time check. Methods inherited from `Object` (`equals`, `hashCode`, `toString`) do not count toward the abstract method count.

**Q2: How does a lambda expression relate to a functional interface at the JVM level?**
> A lambda is compiled using the `invokedynamic` instruction with `LambdaMetafactory` as the bootstrap method. At runtime, `LambdaMetafactory` generates an implementation of the functional interface on-the-fly (as an anonymous class or a direct method handle). This is more efficient than creating explicit anonymous inner classes — the JVM can optimize the implementation per call site.

**Q3: What is the difference between `Predicate<T>`, `Function<T,R>`, and `Consumer<T>`?**
> `Predicate<T>`: takes T, returns boolean — for testing/filtering. `Function<T,R>`: takes T, returns R — for transforming. `Consumer<T>`: takes T, returns void — for side effects. All are functional interfaces in `java.util.function`.

---

## 3.6 Marker Interfaces

### 📖 Definition

A **marker interface** (also called a tag interface) is an interface with **no methods** — it contains no abstract methods, no defaults, no statics. Its sole purpose is to tag a class, marking it as having a certain property or being eligible for certain treatment by the JVM or a framework.

---

### 💡 Why It Exists

Before Java's annotation system (pre-Java 5), marker interfaces were the only mechanism to attach metadata to a class. The JVM and frameworks would inspect `instanceof` checks or reflection to detect the marker.

---

### 🌍 Real-World Analogy

A food safety sticker on packaging — "Contains Allergens" or "Organic Certified". The sticker contains no instructions (no methods). It is purely a tag that the food safety authority (the JVM or a framework) reads and uses to apply special handling.

---

### 🔍 Deep Technical Explanation

```java
// ── BUILT-IN JDK MARKER INTERFACES ───────────────────────────────────

// java.io.Serializable — no methods
// The JVM's ObjectOutputStream checks:
//   if (!(object instanceof Serializable)) throw new NotSerializableException(...)
// Without implementing Serializable, you cannot serialize the object.
// This is a compile-safe, runtime-enforced capability tag.

// java.lang.Cloneable — no methods
// Object.clone() checks if the object implements Cloneable.
// Without it, clone() throws CloneNotSupportedException.

// java.util.RandomAccess — no methods
// Used by Collections.shuffle(), Collections.binarySearch() etc.:
//   if (list instanceof RandomAccess) { use index-based algorithm }
//   else { use iterator-based algorithm }
// ArrayList implements RandomAccess (O(1) get); LinkedList does not.

// ── CUSTOM MARKER INTERFACE ────────────────────────────────────────────

// Domain marker: marks an entity as eligible for audit logging
public interface Auditable {
    // No methods — purely a tag
}

// Domain marker: marks an entity as soft-deletable (not hard-deleted)
public interface SoftDeletable {
    // No methods
}

// Domain marker: marks an event as publishable to the event bus
public interface DomainEvent {
    // No methods
}

// Example usage:
public class UserAccount implements Auditable, SoftDeletable {
    private String username;
    private boolean deleted = false;
    // ... fields
}

public class OrderPlacedEvent implements DomainEvent {
    private final String orderId;
    private final double amount;
    public OrderPlacedEvent(String orderId, double amount) {
        this.orderId = orderId; this.amount = amount;
    }
}

// Framework code that uses the markers via instanceof
public class PersistenceLayer {

    public void save(Object entity) {
        // Check markers and apply appropriate behavior
        if (entity instanceof Auditable) {
            auditLog("SAVE", entity);      // log this save operation
        }
        // ... actual save logic
    }

    public void delete(Object entity) {
        if (entity instanceof SoftDeletable) {
            softDelete(entity);            // set deleted=true instead of hard delete
        } else {
            hardDelete(entity);            // permanent removal
        }
    }

    private void auditLog(String action, Object entity) {
        System.out.printf("[AUDIT] %s: %s%n", action, entity.getClass().getSimpleName());
    }

    private void softDelete(Object entity) {
        System.out.println("[SOFT DELETE] " + entity.getClass().getSimpleName());
        // Use reflection to set a 'deleted' flag instead of removing from DB
    }

    private void hardDelete(Object entity) {
        System.out.println("[HARD DELETE] " + entity.getClass().getSimpleName());
    }
}
```

#### Marker Interface vs Annotation

Since Java 5, **annotations are generally preferred over marker interfaces**:

| Aspect | Marker Interface | Annotation |
|--------|----------------|-----------|
| Syntax | `class Foo implements Serializable` | `@Serializable class Foo` |
| Compile-time check | `instanceof Serializable` | Reflection or annotation processor |
| Multiple markers | Can implement multiple interfaces | Can add multiple annotations |
| Applicable to | Classes/interfaces only | Classes, fields, methods, parameters, packages, modules |
| Runtime detection | `instanceof` (fast) | `getAnnotation()` (reflection — slower) |
| Parameterized | Cannot carry data | Can carry data (`@Deprecated(since="9")`) |

**When to still prefer marker interfaces:**
- When you want to restrict usage to types only (not fields/methods/etc.)
- When `instanceof` at runtime performance matters (faster than annotation reflection)
- When the JVM itself must recognize the marker (`Serializable`, `Cloneable`)

---

### ⚠️ Common Mistakes

1. **Putting methods in a marker interface:** If you add even one abstract method, it stops being a marker — it becomes a contract. Keep markers completely empty.
2. **Using marker interfaces where annotations are more appropriate:** Modern Java frameworks use annotations (`@Entity`, `@Transactional`, `@Audited`). Use annotations for new code unless JVM-level `instanceof` detection is specifically needed.

---

## 3.7 Interface Constants – The Constant Interface Anti-Pattern

### 📖 Definition

An **interface constant** is a `public static final` field declared in an interface. The **Constant Interface Anti-Pattern** is the practice of creating an interface solely to hold constants, then implementing it to gain access to those constants without qualifying them with the interface name.

---

### 🔍 Why It Is an Anti-Pattern

```java
// ❌ ANTI-PATTERN: Constant Interface
public interface MathConstants {
    double PI       = 3.14159265358979;
    double E        = 2.71828182845904;
    int    MAX_ITER = 1000;
}

// ❌ EVEN WORSE: implementing it just to avoid "MathConstants." prefix
public class Calculator implements MathConstants {
    public double circleArea(double r) {
        return PI * r * r;  // 'PI' accessible without prefix — looks like a field of Calculator
    }
    // Problem 1: Calculator now has MathConstants in its public API — exposes the constants
    // Problem 2: 'implements MathConstants' is misleading — Calculator IS-NOT-A MathConstants
    // Problem 3: The constants pollute Calculator's namespace forever (breaking change to remove)
    // Problem 4: Subclasses of Calculator also inherit MathConstants — unwanted
}
```

```java
// ✅ CORRECT APPROACH: Use a final utility class for constants
public final class MathConstants {
    private MathConstants() { } // prevent instantiation

    public static final double PI       = 3.14159265358979;
    public static final double E        = 2.71828182845904;
    public static final int    MAX_ITER = 1000;
}

// Access via class name — clear, unambiguous
public class Calculator {
    public double circleArea(double r) {
        return MathConstants.PI * r * r;
        // Or: use static import for brevity in math-heavy classes:
        // import static MathConstants.PI;
        // return PI * r * r;
    }
}

// ✅ ALTERNATIVELY (Java 5+): Enums for named constants with behavior
public enum HttpStatus {
    OK(200, "OK"),
    NOT_FOUND(404, "Not Found"),
    INTERNAL_SERVER_ERROR(500, "Internal Server Error");

    private final int    code;
    private final String message;

    HttpStatus(int code, String message) { this.code = code; this.message = message; }

    public int    getCode()    { return code; }
    public String getMessage() { return message; }

    public boolean isSuccess() { return code >= 200 && code < 300; }
    public boolean isError()   { return code >= 400; }
}
```

---

### 🎯 Best Practices

- Constants that are logically grouped → **final utility class** with private constructor.
- Constants with associated behavior → **`enum`**.
- Constants truly needed on an interface (rare) → Only if they are genuinely part of the interface's contract (e.g., `Vehicle.MAX_SPEED_KMH`).
- Never implement an interface purely for its constants.

---

## 3.8 Multiple Interface Implementation and Conflict Resolution

### 📖 Definition

A class can `implement` multiple interfaces simultaneously. When two or more of those interfaces define a **default method with the same signature**, a **conflict** arises and the implementing class must resolve it explicitly by overriding the method.

---

### 🌍 Real-World Analogy

You are hired at two companies simultaneously (implementing two interfaces). Both give you a company phone policy (same default method). When someone asks "which phone policy do you follow?" you must state a clear answer (override the method) rather than leaving it ambiguous.

---

### 🔍 Deep Technical Explanation

```java
// ── INTERFACE HIERARCHY FOR CONFLICT DEMO ────────────────────────────

interface Flyable {
    default String move() { return "Flying through the air"; }
    default void takeOff() { System.out.println("Taking off..."); }
}

interface Swimmable {
    default String move() { return "Swimming through water"; }  // SAME signature as Flyable
    default void dive() { System.out.println("Diving..."); }
}

interface Walkable {
    default String move() { return "Walking on ground"; }  // SAME signature again
}

// ── CONFLICT RESOLUTION RULES ─────────────────────────────────────────
// Rule 1: Class always wins over interface (class definition/override beats default)
// Rule 2: More specific interface wins (child interface beats parent interface)
// Rule 3: If still ambiguous → class MUST explicitly override

// CASE 1: Two interfaces with same default — MUST override
public class Duck implements Flyable, Swimmable {

    // MANDATORY OVERRIDE: both Flyable and Swimmable have default move()
    // Compiler error without this: "Duck inherits unrelated defaults for move()"
    @Override
    public String move() {
        // Option A: pick one interface's default
        return Flyable.super.move();     // "Flying through the air"

        // Option B: pick the other interface's default
        // return Swimmable.super.move(); // "Swimming through water"

        // Option C: blend both (most flexible)
        // return Flyable.super.move() + " and " + Swimmable.super.move();
    }

    // No conflict here — only Flyable has takeOff(), only Swimmable has dive()
}

// CASE 2: Three interfaces — same conflict; same resolution requirement
public class PlatypusMonster implements Flyable, Swimmable, Walkable {

    @Override
    public String move() {
        // Must pick or combine; cannot leave ambiguous
        return "Adapting: " + Walkable.super.move();  // chooses Walkable's default
    }
}

// CASE 3: Interface extends another with same default (more-specific wins)
interface Amphibian extends Swimmable {
    @Override
    default String move() { return "Moving as amphibian"; } // overrides Swimmable's default
}

// Frog implements Amphibian (which extends Swimmable)
// Amphibian.move() is MORE SPECIFIC than Swimmable.move() → Amphibian wins; no conflict
public class Frog implements Amphibian {
    // No need to override move() — Amphibian's default is unambiguously most specific
}

// CASE 4: Class method always wins over any interface default
public class Robot implements Flyable {
    @Override
    public String move() { return "Moving on wheels"; }  // class beats interface default
}

// ── MULTIPLE INTERFACE IMPLEMENTATION — COMPLETE EXAMPLE ──────────────

// A document that can be saved, printed, and exported
interface Saveable {
    void save();
    default String getStatus() { return "Saved"; }
}

interface Printable {
    void print();
    default String getStatus() { return "Printed"; }  // conflict with Saveable.getStatus()
}

interface Exportable {
    void export(String format);
    // No getStatus() — no conflict from this one
}

public class Document implements Saveable, Printable, Exportable {

    private String content;
    private String title;

    public Document(String title, String content) {
        this.title   = title;
        this.content = content;
    }

    // MUST resolve the getStatus() conflict from Saveable and Printable
    @Override
    public String getStatus() {
        return Saveable.super.getStatus() + " / " + Printable.super.getStatus();
        // Result: "Saved / Printed"
    }

    @Override
    public void save() {
        System.out.printf("[SAVE] Document '%s' saved to disk%n", title);
    }

    @Override
    public void print() {
        System.out.printf("[PRINT] Printing '%s':%n%s%n", title, content);
    }

    @Override
    public void export(String format) {
        System.out.printf("[EXPORT] '%s' exported as %s%n", title, format.toUpperCase());
    }

    public static void main(String[] args) {
        Document doc = new Document("OOP Guide", "Java OOP content...");

        doc.save();
        doc.print();
        doc.export("PDF");
        System.out.println("Status: " + doc.getStatus()); // Saved / Printed

        // Polymorphism — same object through different interface lenses
        Saveable  s = doc;
        Printable p = doc;
        Exportable e = doc;

        s.save();     // invoked through Saveable interface
        p.print();    // invoked through Printable interface
        e.export("DOCX");
    }
}
```

#### The Diamond Problem — Why Java's Rules Work

```
         Flyable         Swimmable
        (move())         (move())
             \           /
              \         /
               Duck implements
              (must override move())

Java's rule: inheriting two unrelated defaults for the same method → COMPILE ERROR
The class MUST resolve by overriding. This is deterministic and explicit — no silent ambiguity.
```

---

### ⚠️ Common Mistakes

1. **Ignoring the conflict:** The compiler enforces resolution — it will not compile without an override when two unrelated defaults collide.
2. **Calling `super.method()` instead of `InterfaceName.super.method()`:** `super.method()` refers to the parent class's method, not an interface default. Must use `Flyable.super.move()` syntax.
3. **Assuming the first-listed interface wins:** There is no "first wins" rule. If two interfaces have unrelated defaults with the same signature, you MUST override.

---

### ❓ Interview Q&A

**Q1: What is the diamond problem in Java interfaces and how is it resolved?**
> The diamond problem occurs when a class implements two interfaces that both have a `default` method with the same signature. Java resolves it by requiring the implementing class to explicitly override the conflicting method and optionally call a specific interface's default using `InterfaceName.super.methodName()` syntax. This makes the resolution explicit and deterministic, unlike C++'s ambiguous virtual inheritance.

**Q2: What are the three conflict resolution rules for default methods?**
> 1. **Class always wins:** If the class (or its parent class) provides a concrete implementation, it wins over any interface default. 2. **More specific interface wins:** If interface B extends interface A, and both provide a default, B's version wins. 3. **Must override:** If two unrelated interfaces (neither extends the other) both provide a default for the same method, the implementing class MUST override it — compile error otherwise.

---

## 3.9 Sealed Interfaces (Java 17)

### 📖 Definition

A **sealed interface** restricts which classes or interfaces are permitted to implement or extend it. The `sealed` keyword combined with a `permits` clause creates a **closed, exhaustive type hierarchy** — known at compile time. Introduced as preview in Java 15-16, finalized in Java 17.

---

### 💡 Why It Exists

Without sealed interfaces, any class anywhere can implement your interface — the hierarchy is open and unbounded. This creates two problems:
1. **Pattern matching incompleteness:** In a `switch` over an interface type, you cannot be exhaustive — new implementations could exist that you haven't handled.
2. **API surface control:** You want to ship a library with a fixed set of implementations that you control — clients should use them, not extend the hierarchy themselves.

---

### 🌍 Real-World Analogy

A sealed interface is like a **regulated financial product**. Only government-approved institutions can offer "mortgage products" (sealed interface). Private citizens cannot create their own "mortgage type". The list of approved providers (permitted implementors) is fixed and known — enabling regulators (the compiler/JVM) to verify all cases are handled.

---

### 🔍 Deep Technical Explanation

```java
// SEALED INTERFACE — only the listed types may implement it
// Each permitted type must be: final, sealed, or non-sealed
public sealed interface Shape
    permits Circle, Rectangle, Triangle, RegularPolygon {

    double area();
    double perimeter();
    String name();

    // Default: works because all shapes are known
    default String describe() {
        return String.format("%s | Area=%.2f | Perimeter=%.2f", name(), area(), perimeter());
    }
}

// PERMITTED IMPLEMENTORS — each must be in the same package (or module)
// and must be: final, sealed, or non-sealed

// 'final' — cannot be extended further; leaf node
public final class Circle implements Shape {
    private final double radius;

    public Circle(double radius) {
        if (radius <= 0) throw new IllegalArgumentException("Radius must be positive");
        this.radius = radius;
    }

    @Override public double area()      { return Math.PI * radius * radius; }
    @Override public double perimeter() { return 2 * Math.PI * radius; }
    @Override public String name()      { return "Circle(r=" + radius + ")"; }

    public double getRadius() { return radius; }
}

public final class Rectangle implements Shape {
    private final double width, height;

    public Rectangle(double width, double height) {
        this.width = width; this.height = height;
    }

    @Override public double area()      { return width * height; }
    @Override public double perimeter() { return 2 * (width + height); }
    @Override public String name()      { return "Rectangle(" + width + "×" + height + ")"; }

    public double getWidth()  { return width; }
    public double getHeight() { return height; }
}

// 'sealed' again — Triangle is itself sealed, permitting specific subtypes
public sealed class Triangle implements Shape
    permits EquilateralTriangle, RightTriangle {

    protected final double a, b, c; // sides

    public Triangle(double a, double b, double c) {
        if (a + b <= c || b + c <= a || a + c <= b)
            throw new IllegalArgumentException("Invalid triangle sides");
        this.a = a; this.b = b; this.c = c;
    }

    @Override
    public double area() {
        double s = (a + b + c) / 2; // Heron's formula
        return Math.sqrt(s * (s - a) * (s - b) * (s - c));
    }

    @Override
    public double perimeter() { return a + b + c; }

    @Override
    public String name() { return "Triangle(" + a + "," + b + "," + c + ")"; }
}

public final class EquilateralTriangle extends Triangle {
    public EquilateralTriangle(double side) {
        super(side, side, side);
    }

    @Override
    public String name() { return "Equilateral(side=" + a + ")"; }
}

public final class RightTriangle extends Triangle {
    public RightTriangle(double leg1, double leg2) {
        super(leg1, leg2, Math.sqrt(leg1 * leg1 + leg2 * leg2));
    }

    @Override
    public String name() { return "Right(" + a + "," + b + ")"; }
}

// 'non-sealed' — opens the hierarchy; any class can extend RegularPolygon
public non-sealed class RegularPolygon implements Shape {
    protected final int sides;
    protected final double sideLength;

    public RegularPolygon(int sides, double sideLength) {
        if (sides < 3) throw new IllegalArgumentException("Minimum 3 sides");
        this.sides = sides; this.sideLength = sideLength;
    }

    @Override
    public double area() {
        return (sides * sideLength * sideLength) /
               (4 * Math.tan(Math.PI / sides));
    }

    @Override
    public double perimeter() { return sides * sideLength; }

    @Override
    public String name() { return sides + "-gon(side=" + sideLength + ")"; }
}

// Any class may extend RegularPolygon (non-sealed opens it up)
public class Hexagon extends RegularPolygon {
    public Hexagon(double side) { super(6, side); }
    @Override public String name() { return "Hexagon(side=" + sideLength + ")"; }
}
```

#### Sealed Interfaces Enable Exhaustive Pattern Matching (Java 21)

```java
public class SealedShapeDemo {

    // Exhaustive switch — compiler knows ALL possible Shape implementations
    // No 'default' needed — the sealed hierarchy guarantees completeness
    public static String calculateInfo(Shape shape) {
        return switch (shape) {
            case Circle c          -> String.format("Circle: area=%.2f", c.area());
            case Rectangle r       -> String.format("Rect %dx%d: area=%.2f",
                                          (int)r.getWidth(), (int)r.getHeight(), r.area());
            case EquilateralTriangle et -> String.format("Equilateral: area=%.2f", et.area());
            case RightTriangle rt   -> String.format("Right triangle: area=%.2f", rt.area());
            case Triangle t         -> String.format("Triangle: area=%.2f", t.area());
            case RegularPolygon p   -> String.format("%s: area=%.2f", p.name(), p.area());
            // No 'default' needed — the compiler verifies all Shape subtypes are covered!
            // If you add a new 'permits' type, this switch becomes a COMPILE ERROR — forcing you to handle it
        };
    }

    public static void main(String[] args) {
        Shape[] shapes = {
            new Circle(5),
            new Rectangle(4, 6),
            new EquilateralTriangle(3),
            new RightTriangle(3, 4),
            new Hexagon(2)
        };

        for (Shape s : shapes) {
            System.out.println(s.describe());
            System.out.println("  → " + calculateInfo(s));
        }
    }
}
```

---

### ⚠️ Common Mistakes

1. **Permitted class in wrong package:** All permitted classes must be in the same package as the sealed interface (or the same module if using JPMS). Compile error otherwise.
2. **Permitted class not declaring its own modifier:** Every permitted class MUST be `final`, `sealed`, or `non-sealed`. Omitting this is a compile error.
3. **Using `non-sealed` carelessly:** `non-sealed` re-opens the hierarchy — any class can extend. This undermines exhaustiveness. Use only when genuinely needed.
4. **Missing `permits` clause for same-file classes:** In some configurations, the `permits` clause can be inferred (if all permitted types are in the same compilation unit), but explicitly listing them is clearer and avoids surprises.

---

### 🔄 Java Version Evolution

| Version | Change |
|---------|--------|
| Java 15 | Sealed classes/interfaces as preview |
| Java 16 | Sealed classes/interfaces (second preview) |
| Java 17 | Sealed classes/interfaces finalized |
| Java 21 | Pattern matching for switch uses sealed hierarchies for exhaustiveness checking |

---

### 🎯 Best Practices

1. **Use sealed interfaces for domain modeling** where the set of cases is known and controlled: `Result` (Success/Failure), `Payment` (CreditCard/BankTransfer/Crypto), `JsonValue` (JsonString/JsonNumber/JsonBoolean/JsonNull/JsonArray/JsonObject).
2. **Pair sealed interfaces with pattern matching switch** — the combination is the most powerful. Exhaustive switches enforce handling of all cases at compile time.
3. **Prefer `final` for leaf nodes** — signals the hierarchy ends here; clearest intent.
4. **Use `non-sealed` reluctantly** — only when third-party extension is a legitimate use case for that specific node.

---

## 3.10 Abstract Class vs Interface – 20-Point Definitive Comparison

> This is one of the most common and most misunderstood interview topics. Master every dimension.

---

### 🔍 The Complete Comparison

| # | Dimension | Abstract Class | Interface |
|---|-----------|---------------|-----------|
| 1 | **Keyword** | `abstract class` | `interface` |
| 2 | **Instantiation** | Cannot be instantiated | Cannot be instantiated |
| 3 | **Instance fields** | Yes — any access modifier | No — only `public static final` constants |
| 4 | **Instance state** | Yes — can hold and manage state | No — stateless contract |
| 5 | **Constructor** | Yes — called via `super()` | No |
| 6 | **Abstract methods** | Yes — zero or more | Yes — zero or more (before Java 8: all methods; Java 8+: mixed) |
| 7 | **Concrete methods** | Yes — any method can have a body | Only `default`, `static`, `private` (Java 8-9+) |
| 8 | **Multiple inheritance** | Single: `extends` one class | Multiple: `implements` many interfaces |
| 9 | **Inheritance keyword** | `extends` | `implements` |
| 10 | **Method access** | Any modifier (`private`, `protected`, `public`) | Only `public` (abstract/default/static); `private` (Java 9+) |
| 11 | **Performance** | `invokevirtual` (vtable — fast) | `invokeinterface` (itable — optimized by JIT) |
| 12 | **IS-A semantics** | Strong semantic IS-A relationship | Capability/role contract |
| 13 | **When to use** | Shared state + partial implementation | Define a role/capability or API contract |
| 14 | **Template Method pattern** | Natural home for it | Possible but awkward |
| 15 | **Sealed restriction** | Can be `sealed` (Java 17) | Can be `sealed` (Java 17) |
| 16 | **Annotation target** | Yes (use `@interface` for annotation type) | Yes |
| 17 | **Default value for fields** | JVM assigns defaults (0, null, false) | Fields must be `= value` (constants) |
| 18 | **Typical examples** | `AbstractList`, `HttpServlet`, `Thread` | `List`, `Runnable`, `Comparable`, `Serializable` |
| 19 | **Functional interface** | Never (requires one SAM; abstract classes can have many) | Yes, if exactly one abstract method |
| 20 | **Evolving without breaking** | Adding `protected`/`private` methods is safe; adding abstract methods breaks subclasses | Adding `default` methods is backwards-compatible (Java 8+) |

---

### 🔍 Decision Flowchart

```
Question 1: Does the new type need to share STATE (instance fields) with all subclasses?
  YES → Abstract Class
  NO  → Continue

Question 2: Is the relationship a true IS-A? Would all subclasses always "be" this type?
  YES, strongly → Abstract Class
  NO/MAYBE  → Continue

Question 3: Should unrelated classes from different hierarchies be able to use this contract?
  YES → Interface
  NO  → Continue

Question 4: Does the class need to fulfill multiple roles simultaneously?
  YES → Interface (implement multiple)
  NO  → Either; prefer Interface for flexibility

Question 5: Do you need partial implementation with protected utility methods?
  YES → Abstract Class
  NO  → Interface with default methods
```

---

### 💻 The Definitive Side-by-Side Code Comparison

```java
// ── ABSTRACT CLASS — when IS-A + shared state + partial impl ─────────
public abstract class DatabaseRepository<T, ID> {

    // INSTANCE STATE — shared by all implementations
    protected final String tableName;
    protected final java.sql.Connection connection; // shared DB connection

    // CONSTRUCTOR — initializes shared state
    protected DatabaseRepository(String tableName, java.sql.Connection conn) {
        this.tableName  = tableName;
        this.connection = conn;
    }

    // CONCRETE METHODS — using shared state
    protected void logQuery(String query) {
        System.out.printf("[DB:%s] %s%n", tableName, query);
    }

    protected void beginTransaction() throws java.sql.SQLException {
        connection.setAutoCommit(false);
    }

    protected void commit() throws java.sql.SQLException {
        connection.commit();
    }

    // ABSTRACT METHODS — each repository provides its own SQL and mapping
    public abstract T findById(ID id);
    public abstract java.util.List<T> findAll();
    public abstract void save(T entity);
    public abstract void delete(ID id);

    // TEMPLATE METHOD — algorithm skeleton using abstract steps
    public final void saveWithTransaction(T entity) {
        try {
            beginTransaction();
            save(entity);          // abstract — subclass provides
            commit();
            logQuery("COMMITTED save of " + entity);
        } catch (java.sql.SQLException e) {
            try { connection.rollback(); } catch (java.sql.SQLException ex) { }
            throw new RuntimeException("Save failed: " + e.getMessage(), e);
        }
    }
}

// Concrete implementation
public class UserRepository extends DatabaseRepository<User, Long> {

    public UserRepository(java.sql.Connection conn) {
        super("users", conn);
    }

    @Override
    public User findById(Long id) {
        logQuery("SELECT * FROM " + tableName + " WHERE id=" + id);
        // ... JDBC logic ...
        return null; // placeholder
    }

    @Override
    public java.util.List<User> findAll() {
        logQuery("SELECT * FROM " + tableName);
        return new java.util.ArrayList<>();
    }

    @Override
    public void save(User user) {
        logQuery("INSERT INTO " + tableName + " VALUES (...)");
        // ... JDBC logic ...
    }

    @Override
    public void delete(Long id) {
        logQuery("DELETE FROM " + tableName + " WHERE id=" + id);
    }
}

// Placeholder for compilation
class User { }

// ── INTERFACE — when defining a CAPABILITY/ROLE ───────────────────────
public interface CacheRepository<T, ID> {
    // NO instance state — stateless contract
    // ANY class can implement this, regardless of its hierarchy

    T   findById(ID id);
    void put(ID id, T entity);
    void evict(ID id);
    void evictAll();

    default boolean contains(ID id) { return findById(id) != null; }

    default T getOrLoad(ID id, java.util.function.Supplier<T> loader) {
        T cached = findById(id);
        if (cached != null) return cached;
        T loaded = loader.get();
        put(id, loaded);
        return loaded;
    }

    static <T, ID> CacheRepository<T, ID> inMemory() {
        return new CacheRepository<>() {
            private final java.util.Map<ID, T> map = new java.util.HashMap<>();

            @Override public T   findById(ID id)           { return map.get(id); }
            @Override public void put(ID id, T e)          { map.put(id, e); }
            @Override public void evict(ID id)             { map.remove(id); }
            @Override public void evictAll()               { map.clear(); }
        };
    }
}

// Can be implemented by ANY class — not restricted to a hierarchy
// UserRepository could implement BOTH DatabaseRepository AND CacheRepository:
// (not shown — but illustrates flexibility)
```

---

### ❓ Interview Q&A — The Hard Questions

**Q1: If interfaces can now have default methods, why use abstract classes at all?**
> Abstract classes serve when you need **instance state** (fields that store per-object data), which interfaces cannot have. Abstract classes also provide `protected` methods and constructors — mechanisms for internal code sharing with subclasses that interfaces cannot replicate. Additionally, abstract classes express a strong IS-A semantic: `UserRepository IS-A DatabaseRepository`. Interfaces express capability: `UserRepository CAN BE CACHED`. Use abstract classes when state + IS-A + partial implementation are all needed; interfaces for stateless capability contracts.

**Q2: Can an abstract class implement an interface without providing method implementations?**
> Yes. An abstract class implementing an interface is not required to implement the interface's abstract methods — it can declare them as abstract itself and defer implementation to its concrete subclasses. The concrete subclass must then implement all remaining abstract methods. This is how `AbstractList` works: it implements `List` but leaves `get()` and `size()` abstract.

**Q3: What happens if an abstract class and an interface both have a default method with the same signature, and a class extends the abstract class and implements the interface?**
> The class wins (Rule 1: class always wins over interface). The concrete method in the abstract class (or inherited from the parent class hierarchy) takes precedence over the interface's default. This is always unambiguous — class hierarchy beats interface defaults.

**Q4: Why cannot interfaces have instance state?**
> Because interfaces can be implemented by multiple unrelated classes, and interfaces support multiple inheritance. If interface fields were instance state, two interfaces with identically-named fields would create ambiguity in a class implementing both. The Java designers resolved this by making all interface fields implicitly `public static final` — class-level, shared, constant.

**Q5: How has the line between abstract classes and interfaces blurred since Java 8?**
> Java 8 default methods gave interfaces concrete behavior — something only abstract classes had before. Java 9 private methods gave interfaces internal helpers. The remaining practical differences are: (1) interfaces cannot have instance state — they remain stateless; (2) interfaces cannot have constructors; (3) interfaces cannot have `protected` methods; (4) only one abstract class can be extended (single inheritance). These four distinctions are what still make abstract classes uniquely useful.

---

*End of PART 3 – INTERFACES & ABSTRACTION (ADVANCED)*

*Type **continue** to proceed to PART 4 – ADVANCED OOP (Inner Classes, Lambdas, Generics, Records, Sealed Classes).*

---

# PART 4 – ADVANCED OOP

> This part covers the constructs that separate intermediate Java programmers from senior ones: inner classes, lambdas, generics with type erasure, enums as full OOP citizens, records, sealed classes, and pattern matching. Every modern Java codebase uses these daily.

---

## 4.1 Inner Classes – All 4 Types with Deep Use Cases

### 📖 Definition

An **inner class** is a class defined inside another class. Java has four distinct types, each with different relationships to the outer class, different memory characteristics, and different use cases.

---

### 💡 Why It Exists

Sometimes a class exists purely to serve another class — it is an implementation detail with no independent meaning. Defining it inside the outer class co-locates the related code, hides the implementation from the outside world, and — for non-static inner classes — gives direct access to the outer instance's members.

---

### 🌍 Real-World Analogy

A car engine (`OuterClass`) has internal components — a fuel injector, a valve, a spark plug — that exist solely in the context of that engine. You wouldn't sell a "fuel injector for Car Model X" as a standalone product in a general store. It lives inside the engine, works with the engine's parts, and has no purpose outside it. Inner classes are those engine-internal components.

---

### 🔍 Deep Technical Explanation

#### Type 1: Non-Static Inner Class (Member Inner Class)

```java
public class OuterClass {

    private String outerField = "I am outer";
    private int    secret     = 42;

    // NON-STATIC INNER CLASS
    // - Has an implicit reference to the enclosing OuterClass instance
    // - Can access ALL outer members (even private) directly
    // - Cannot have static members (except static final constants)
    // - JVM represents it as: OuterClass$Inner.class
    public class Inner {

        private String innerField = "I am inner";

        public void display() {
            // Direct access to outer instance's private members — no getter needed
            System.out.println("Outer field: " + outerField);  // outer's field
            System.out.println("Secret:      " + secret);      // outer's private
            System.out.println("Inner field: " + innerField);  // own field

            // Disambiguate when names clash:
            // OuterClass.this.field  → outer's field
            // this.field             → inner's field
        }

        public void modify() {
            outerField = "Modified by inner"; // inner CAN modify outer's fields
        }
    }

    public void demonstrateInner() {
        Inner inner = new Inner(); // created in context of 'this' outer instance
        inner.display();
    }
}

// CREATING A NON-STATIC INNER CLASS — requires outer instance first
class InnerClassDemo {
    public static void main(String[] args) {
        OuterClass outer = new OuterClass();

        // Must go through the outer instance
        OuterClass.Inner inner = outer.new Inner();  // outer.new Syntax
        inner.display();

        // outer.new — tells JVM which outer instance this inner belongs to
        // The inner object holds a hidden reference: OuterClass.this
    }
}
```

**JVM Memory — Non-Static Inner Class:**
```
Heap
┌─────────────────────────────────────────────────┐
│  OuterClass object                               │
│  ┌─────────────────────────────────────────┐    │
│  │ outerField: "I am outer"                │    │
│  │ secret: 42                              │    │
│  └─────────────────────────────────────────┘    │
│           ↑                                      │
│           │ hidden reference (this$0)            │
│  OuterClass$Inner object                         │
│  ┌─────────────────────────────────────────┐    │
│  │ this$0: reference to outer   ←──────────┤    │
│  │ innerField: "I am inner"                │    │
│  └─────────────────────────────────────────┘    │
└─────────────────────────────────────────────────┘
```

The compiler synthesizes a hidden constructor parameter `OuterClass this$0` — this is the mechanism by which inner class accesses outer members.

---

#### Type 2: Static Nested Class

```java
public class Configuration {

    private static String appName = "MyApp";
    private String instanceId;

    // STATIC NESTED CLASS
    // - NO reference to the enclosing instance (no this$0 hidden field)
    // - Can access ONLY static members of the outer class
    // - Can have its own static members
    // - Instantiated without an outer instance
    // - Use case: logically grouped helper class; builder; DTO associated with outer
    public static class Builder {

        private String host    = "localhost";
        private int    port    = 8080;
        private boolean ssl    = false;

        public Builder host(String host)  { this.host = host;  return this; }
        public Builder port(int port)     { this.port = port;  return this; }
        public Builder ssl(boolean ssl)   { this.ssl  = ssl;   return this; }

        public Configuration build() {
            Configuration cfg = new Configuration();
            System.out.println("Building config for " + appName); // static outer — OK
            // cfg.instanceId is instance field — accessible because build() creates the outer
            cfg.instanceId = host + ":" + port + (ssl ? " (SSL)" : "");
            return cfg;
        }
    }

    @Override
    public String toString() { return "Configuration{" + instanceId + "}"; }
}

class StaticNestedDemo {
    public static void main(String[] args) {
        // No outer instance needed — just class name
        Configuration cfg = new Configuration.Builder()
            .host("api.example.com")
            .port(443)
            .ssl(true)
            .build();

        System.out.println(cfg); // Configuration{api.example.com:443 (SSL)}
    }
}
```

---

#### Type 3: Local Inner Class

```java
public class LocalClassDemo {

    public java.util.List<String> filterAndTransform(
            java.util.List<String> input, String prefix) {

        // LOCAL CLASS — defined inside a method body
        // - Visible only within the method where it is defined
        // - Can access: method parameters + local variables IF effectively final
        // - Use case: complex logic scoped to a single method; rarely used in modern Java
        //             (lambdas replaced most use cases)
        class PrefixedItem {
            private final String value;

            PrefixedItem(String raw) {
                // 'prefix' is a method parameter — effectively final, accessible here
                this.value = prefix + ": " + raw.toUpperCase();
            }

            String getValue() { return value; }
        }

        java.util.List<String> result = new java.util.ArrayList<>();
        for (String s : input) {
            if (s.length() > 3) {                   // only process items longer than 3 chars
                result.add(new PrefixedItem(s).getValue());
            }
        }
        return result;
    }

    public static void main(String[] args) {
        LocalClassDemo demo = new LocalClassDemo();
        java.util.List<String> data = java.util.Arrays.asList("hi", "hello", "world", "ok", "java");
        System.out.println(demo.filterAndTransform(data, "ITEM"));
        // [ITEM: HELLO, ITEM: WORLD, ITEM: JAVA]
    }
}
```

---

#### Type 4: Anonymous Inner Class

```java
import java.util.*;

public class AnonymousClassDemo {

    // Abstract base for demo
    abstract static class Greeting {
        abstract String greet(String name);
        void display(String name) { System.out.println(greet(name)); }
    }

    public static void main(String[] args) {

        // ANONYMOUS CLASS — a one-off class created and instantiated at the same time
        // - No name; defined inline; extends a class OR implements an interface
        // - Can access effectively final local variables
        // - Use case: event listeners, comparators, one-time strategy implementations
        //             Largely replaced by lambdas in Java 8+

        // Anonymous class extending an abstract class:
        Greeting formal = new Greeting() {
            @Override
            String greet(String name) { return "Good day, " + name + "."; }
            // can add new methods/fields here, but they aren't accessible from outside
        };

        // Anonymous class implementing an interface:
        Comparator<String> byLength = new Comparator<String>() {
            @Override
            public int compare(String a, String b) {
                return Integer.compare(a.length(), b.length());
            }
        };

        // Since Java 8: lambda replaces anonymous class for functional interfaces
        Comparator<String> byLengthLambda = (a, b) -> Integer.compare(a.length(), b.length());

        formal.display("Alice");  // "Good day, Alice."

        List<String> words = new ArrayList<>(Arrays.asList("banana", "apple", "kiwi", "fig"));
        words.sort(byLength);
        System.out.println(words); // [fig, kiwi, apple, banana]

        words.sort(byLengthLambda);
        System.out.println(words); // same — lambda equivalent
    }
}
```

---

### ⚠️ Common Mistakes

1. **Non-static inner class memory leak:** A non-static inner class holds a strong reference to its outer instance. If the inner class instance is long-lived (e.g., registered as an event listener that is never removed), the outer class cannot be GC'd — a classic Android/Swing memory leak. **Fix:** Use a static nested class with a `WeakReference` to the outer.
2. **Trying to instantiate non-static inner class without outer:** `new OuterClass.Inner()` fails. Must use `outer.new Inner()`.
3. **Accessing non-effectively-final variables from local/anonymous class:** Local variables captured must not be reassigned after capture. The compiler enforces this.
4. **Overusing non-static inner classes:** If the inner class doesn't need access to the outer instance's state, make it `static` — avoids the hidden reference and potential memory leaks.

---

### 🔄 Java Version Evolution

| Version | Change |
|---------|--------|
| Java 1.1 | All four inner class types introduced |
| Java 8 | Lambda expressions largely replace anonymous classes for functional interfaces |
| Java 16 | Local classes and anonymous classes can define static members |

---

### 🎯 Best Practices

1. **Default to static nested classes** — no outer reference, no leak risk, clearly independent.
2. **Use non-static inner classes** only when the inner class genuinely needs to operate on the outer instance's private state.
3. **Prefer lambdas over anonymous classes** for single-method interfaces (Java 8+).
4. **Avoid long-lived non-static inner class instances** — use `WeakReference<OuterClass>` if needed.

---

### ❓ Interview Q&A

**Q1: What is the difference between a static nested class and a non-static inner class?**
> A non-static inner class holds an implicit reference to the enclosing outer instance (`this$0`), can access all outer members including private ones, and requires an outer instance to be created (`outer.new Inner()`). A static nested class has no outer reference, can only access static outer members, and is instantiated directly (`new Outer.Nested()`). Static nested classes do not risk memory leaks; non-static ones do.

**Q2: Why does a non-static inner class cause a memory leak in Android/Swing?**
> The non-static inner class holds a hidden strong reference to its enclosing outer class instance. If an inner class instance is registered as a listener and never removed, it stays reachable. The outer class — often an Activity or Window — cannot be GC'd even after it is logically "finished". Fix: use static nested class + `WeakReference<Outer>`.

**Q3: What is an effectively final variable? Why must captured variables be effectively final?**
> A variable is effectively final if it is never reassigned after its initial assignment (even without the `final` keyword). Inner classes and lambdas capture a copy of the variable's value at the time of capture. If the variable could change after capture, the inner class would hold a stale copy — inconsistent state. Making them effectively final guarantees the captured copy is always correct.

---

## 4.2 Anonymous Classes

*(Covered comprehensively in 4.1 Type 4 — see above for definition, code, and JVM behavior)*

**Additional Key Points:**

```java
// Anonymous classes vs lambdas — when anonymous classes are STILL needed:

// 1. When the target type is NOT a functional interface (needs multiple methods)
Comparator<String> multiMethod = new Comparator<String>() {
    @Override
    public int compare(String a, String b) { return a.compareTo(b); }
    // If Comparator had another abstract method, a lambda couldn't be used
};

// 2. When you need to add state to the anonymous class
Runnable stateful = new Runnable() {
    private int count = 0;          // state — impossible in a lambda
    @Override
    public void run() { System.out.println("Run #" + (++count)); }
};
stateful.run(); // Run #1
stateful.run(); // Run #2 — state persists

// 3. When creating an instance initializer (e.g., for double-brace initialization)
// NOTE: double-brace initialization is an anti-pattern — creates anonymous subclass
// ❌ ANTI-PATTERN — do not use in production
Map<String, Integer> map = new HashMap<String, Integer>() {{
    put("a", 1);
    put("b", 2);
    // Creates an anonymous subclass of HashMap — memory waste, serialization problems
}};
// ✅ CORRECT (Java 9+)
Map<String, Integer> map2 = Map.of("a", 1, "b", 2);
```

---

## 4.3 Lambda Expressions (Java 8) – Full Coverage

### 📖 Definition

A **lambda expression** is a concise, anonymous function — it has parameters, a body, and can be passed as a value. In Java, a lambda is syntactic sugar for creating an instance of a **functional interface**. Lambdas enable functional programming style in Java's OOP framework.

---

### 💡 Why It Exists

Before Java 8, passing behavior required verbose anonymous inner classes — 5–10 lines of boilerplate for a one-liner operation. Sorting, filtering, threading all suffered from this verbosity. Lambdas make behavior a first-class value: pass a function to a method just as you pass a number or string.

---

### 🌍 Real-World Analogy

A lambda is like a **sticky note with instructions**: "Sort these by last name." You hand the note to the sorting function. You don't need to create a formal document, hire a named employee, or define a full procedure. The note is a one-off instruction that gets executed and discarded.

---

### 🔍 Deep Technical Explanation

#### Lambda Syntax — All Forms

```java
import java.util.*;
import java.util.function.*;

public class LambdaSyntaxGuide {
    public static void main(String[] args) {

        // ── SYNTAX FORMS ─────────────────────────────────────────────────

        // Form 1: No parameters
        Runnable r1 = () -> System.out.println("No params");

        // Form 2: One parameter — parentheses optional
        Consumer<String> c1 = s -> System.out.println(s);         // parens optional
        Consumer<String> c2 = (String s) -> System.out.println(s); // explicit type

        // Form 3: Multiple parameters
        BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b;

        // Form 4: Single expression (implicit return)
        Function<String, Integer> len = s -> s.length();    // no return keyword

        // Form 5: Block body (explicit return required)
        Function<String, String> process = s -> {
            String trimmed = s.trim();                      // multiple statements
            return trimmed.toUpperCase();                   // explicit return
        };

        // Form 6: With throws (checked exception in lambda body needs try-catch)
        Runnable withException = () -> {
            try {
                Thread.sleep(10);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        };

        // ── USING LAMBDAS ─────────────────────────────────────────────────

        // As method argument
        List<String> names = new ArrayList<>(Arrays.asList("Charlie", "Alice", "Bob"));
        names.sort((a, b) -> a.compareTo(b));               // lambda as Comparator
        System.out.println(names);                           // [Alice, Bob, Charlie]

        // Stored in a variable and used multiple times
        Predicate<Integer> isEven = n -> n % 2 == 0;
        System.out.println(isEven.test(4));  // true
        System.out.println(isEven.test(7));  // false

        // Returned from a method
        Comparator<String> comparator = getComparator(true);
        names.sort(comparator);
        System.out.println(names); // [Charlie, Bob, Alice] (reverse)

        // ── VARIABLE CAPTURE ─────────────────────────────────────────────

        final String prefix = "Hello";              // effectively final
        String suffix       = "!";                  // effectively final (never reassigned)
        int    base         = 10;                   // effectively final

        Function<String, String> greeter = name -> prefix + ", " + name + suffix;
        System.out.println(greeter.apply("Alice")); // "Hello, Alice!"

        // prefix = "Hi";  // would break the lambda — compile error
        // base++;         // would break the lambda — compile error

        // Can read but NEVER write to captured variables inside lambda
    }

    static Comparator<String> getComparator(boolean reversed) {
        if (reversed) {
            return (a, b) -> b.compareTo(a);    // lambda returned from method
        }
        return (a, b) -> a.compareTo(b);
    }
}
```

#### Lambda Internals — invokedynamic and LambdaMetafactory

```
How javac compiles: names.sort((a, b) -> a.compareTo(b));

Bytecode (simplified):
  invokedynamic #compare()  ← bootstrap: LambdaMetafactory.metafactory()
                              ← captures: nothing (non-capturing lambda)

At runtime (first call):
  LambdaMetafactory generates a class that implements Comparator<String>
  with compare() calling the lambda body (a static synthetic method in your class)
  The generated class is cached — subsequent calls reuse it

Result:
  - Non-capturing lambdas: single shared instance (like a singleton)
  - Capturing lambdas (capture variables): new instance per invocation
  - Significantly more efficient than anonymous inner class (no .class file on disk)
```

#### Lambda vs Anonymous Class — Key Differences

```java
// ANONYMOUS CLASS:
Runnable anon = new Runnable() {
    @Override
    public void run() {
        System.out.println(this);          // 'this' = the anonymous class instance
        System.out.println(this.getClass()); // AnonymousClassDemo$1
    }
};

// LAMBDA:
Runnable lambda = () -> {
    // 'this' inside a lambda = the ENCLOSING CLASS instance, not the lambda
    // Lambdas do NOT create a new 'this' scope
    System.out.println(this);              // 'this' = enclosing object
    // System.out.println(super.method()); // can access enclosing super
};

// KEY DIFFERENCE: 'this' in a lambda refers to the enclosing instance
// 'this' in an anonymous class refers to the anonymous class instance itself
```

#### Practical Lambda Patterns

```java
import java.util.*;
import java.util.function.*;
import java.util.stream.*;

public class LambdaPatterns {

    // ── STRATEGY PATTERN WITH LAMBDA ─────────────────────────────────
    @FunctionalInterface
    interface DiscountStrategy {
        double apply(double originalPrice);
    }

    static double calculatePrice(double price, DiscountStrategy strategy) {
        return strategy.apply(price);
    }

    // ── DECORATOR PATTERN WITH LAMBDA ────────────────────────────────
    static <T> Consumer<T> withLogging(Consumer<T> action, String actionName) {
        return item -> {
            System.out.println("[LOG] Starting: " + actionName);
            action.accept(item);
            System.out.println("[LOG] Completed: " + actionName);
        };
    }

    // ── LAZY EVALUATION ───────────────────────────────────────────────
    static String expensiveOperation() {
        System.out.println("Computing...");
        return "result";
    }

    static void processIfNeeded(boolean condition, Supplier<String> lazyValue) {
        if (condition) {
            System.out.println(lazyValue.get()); // only computed if needed
        }
    }

    public static void main(String[] args) {
        // Strategy via lambda
        double price = 100.0;
        System.out.println(calculatePrice(price, p -> p * 0.9));     // 10% off: 90.0
        System.out.println(calculatePrice(price, p -> p - 15));      // flat $15 off: 85.0
        System.out.println(calculatePrice(price, p -> p * 0.8 - 5)); // 20% off then -$5: 75.0

        // Decorator
        Consumer<String> save  = s -> System.out.println("Saving: " + s);
        Consumer<String> loggedSave = withLogging(save, "save");
        loggedSave.accept("document.txt");

        // Lazy evaluation — expensive only if condition true
        processIfNeeded(false, LambdaPatterns::expensiveOperation); // never computes
        processIfNeeded(true,  LambdaPatterns::expensiveOperation); // computes once
    }
}
```

---

### ⚠️ Common Mistakes

1. **Mutating captured variables:** The variable must be effectively final. `int count = 0; lambda = () -> count++;` — compile error. Use `int[]` array hack or `AtomicInteger` for mutable counters in lambdas.
2. **Checked exceptions in lambdas:** Standard functional interfaces don't declare checked exceptions. Wrap in a helper that converts to `RuntimeException`, or define a custom functional interface with `throws`.
3. **Assuming lambdas are always faster:** Capturing lambdas (capturing local variables) create a new instance per call. For extremely hot paths, profile before assuming lambda = fast.
4. **`this` reference confusion:** Inside a lambda, `this` is the enclosing class instance — not the lambda. Inside an anonymous class, `this` is the anonymous class.

---

## 4.4 Method References – All 4 Types

### 📖 Definition

A **method reference** is shorthand for a lambda that does nothing but call an existing method. Where a lambda says "call this method with these arguments," a method reference says "use this method directly." There are exactly 4 types.

---

### 🔍 Deep Technical Explanation

```java
import java.util.*;
import java.util.function.*;
import java.util.stream.*;

public class MethodReferencesAllTypes {

    // ── TYPE 1: Static Method Reference ──────────────────────────────
    // Syntax: ClassName::staticMethodName
    // Lambda equivalent: (args) -> ClassName.staticMethod(args)
    static int doubleIt(int n) { return n * 2; }
    static boolean isPositive(int n) { return n > 0; }

    // ── TYPE 2: Instance Method Reference on a Specific Instance ─────
    // Syntax: instance::instanceMethodName
    // Lambda equivalent: (args) -> specificInstance.method(args)
    private String prefix = "[INFO] ";
    String addPrefix(String s) { return prefix + s; }

    // ── TYPE 3: Instance Method Reference on an Arbitrary Instance ────
    // Syntax: ClassName::instanceMethodName
    // Lambda equivalent: (instance, args) -> instance.method(args)
    // First parameter of the lambda becomes the instance on which to call the method

    // ── TYPE 4: Constructor Reference ─────────────────────────────────
    // Syntax: ClassName::new
    // Lambda equivalent: (args) -> new ClassName(args)

    public static void main(String[] args) {

        // ── TYPE 1: Static method reference ──────────────────────────
        Function<Integer, Integer> doubler    = MethodReferencesAllTypes::doubleIt;
        Predicate<Integer>         positive   = MethodReferencesAllTypes::isPositive;

        // Lambda equivalent:
        Function<Integer, Integer> doublerLambda  = n -> MethodReferencesAllTypes.doubleIt(n);
        Predicate<Integer>         positiveLambda = n -> MethodReferencesAllTypes.isPositive(n);

        System.out.println(doubler.apply(21));    // 42
        System.out.println(positive.test(-5));    // false

        // Common static method refs from JDK
        Function<String, Integer> parse  = Integer::parseInt;  // Integer.parseInt(s)
        Function<Object, String>  str    = String::valueOf;     // String.valueOf(obj)
        System.out.println(parse.apply("42"));   // 42
        System.out.println(str.apply(3.14));     // "3.14"

        // ── TYPE 2: Instance method ref on specific instance ──────────
        MethodReferencesAllTypes demo = new MethodReferencesAllTypes();
        Function<String, String> prefixer = demo::addPrefix;
        // Lambda: s -> demo.addPrefix(s)
        System.out.println(prefixer.apply("Server started")); // "[INFO] Server started"

        // Common use: specific object method
        List<String> names = Arrays.asList("Alice", "Bob", "Charlie");
        StringBuilder sb = new StringBuilder();
        names.forEach(sb::append); // sb.append(each name) — specific instance 'sb'
        System.out.println(sb);    // "AliceBobCharlie"

        // ── TYPE 3: Instance method ref on arbitrary instance ─────────
        // The first lambda parameter becomes the object to call the method on
        Function<String, String>   toUpper = String::toUpperCase;
        // Lambda: s -> s.toUpperCase()  — 's' is the arbitrary String instance

        Function<String, Integer>  length  = String::length;
        // Lambda: s -> s.length()

        BiFunction<String,String,Boolean> startsWith = String::startsWith;
        // Lambda: (s, prefix) -> s.startsWith(prefix)

        Predicate<String>          blank   = String::isBlank;
        // Lambda: s -> s.isBlank()

        System.out.println(toUpper.apply("hello")); // "HELLO"
        System.out.println(length.apply("Java"));   // 4
        System.out.println(startsWith.apply("Hello", "He")); // true
        System.out.println(blank.test("   "));               // true

        // ── TYPE 4: Constructor reference ────────────────────────────
        Supplier<ArrayList<String>>     listFactory  = ArrayList::new;
        // Lambda: () -> new ArrayList<String>()

        Function<String, StringBuilder> sbFactory    = StringBuilder::new;
        // Lambda: s -> new StringBuilder(s)

        BiFunction<String,Integer,String> repeatStr  = String::new; // rarely useful
        // Usually used with custom classes:

        Function<String, RuntimeException> exFactory = RuntimeException::new;
        // Lambda: msg -> new RuntimeException(msg)

        ArrayList<String> newList = listFactory.get();
        newList.add("Hello");
        System.out.println(newList); // [Hello]

        // Common: factory for stream collect
        List<String> words = Arrays.asList("lambda", "method", "reference", "stream");
        List<String> upper = words.stream()
            .map(String::toUpperCase)          // Type 3: arbitrary instance
            .collect(Collectors.toList());
        System.out.println(upper); // [LAMBDA, METHOD, REFERENCE, STREAM]

        // ── COMPLETE COMPARISON: Lambda vs Method Reference ───────────
        // All four forms side-by-side for one operation: "convert String to Integer"
        Function<String, Integer> f1 = s -> Integer.parseInt(s);  // lambda
        Function<String, Integer> f2 = Integer::parseInt;          // static method ref (Type 1)
        // Both are identical in behavior — method reference is just more concise
    }
}
```

---

### ⚠️ Common Mistakes

1. **Type 3 vs Type 2 confusion:** `String::toUpperCase` — is this a specific instance or arbitrary instance method ref? Since `toUpperCase` is an instance method but no specific instance is given, it's Type 3 (arbitrary instance). The first lambda parameter becomes the instance.
2. **Constructor reference with wrong signature:** `ArrayList::new` is a `Supplier<ArrayList>` (no-arg constructor). If you need `new ArrayList(int initialCapacity)`, use `Function<Integer, ArrayList>` → `ArrayList::new` resolves to the `ArrayList(int)` constructor.
3. **Overloaded methods with method references:** If a class has multiple overloads, `Integer::parseInt` could be ambiguous. The compiler uses the functional interface's signature to resolve the overload.

---

### 🎯 Best Practices

1. **Use method references when they improve readability.** `String::toUpperCase` reads as "convert to uppercase" — clearer than `s -> s.toUpperCase()` for familiar methods.
2. **Don't force method references when lambdas are clearer.** `n -> n * 2 + 1` as a method reference requires creating a named method — over-engineering a simple expression.
3. **Prefer constructor references in factory/builder contexts** — `ArrayList::new` clearly signals "create a new list."

---

## 4.5 Generics – Full Coverage

### 📖 Definition

**Generics** allow classes, interfaces, and methods to operate on **type parameters** — placeholders for actual types that are resolved at compile time. They provide compile-time type safety without runtime overhead (due to type erasure).

---

### 💡 Why It Exists

Before Java 5, collections stored `Object`:
```java
List list = new ArrayList();
list.add("Hello");
list.add(42);               // no error — accepts any Object
String s = (String) list.get(1); // ClassCastException at runtime — "42" is Integer!
```
Generics move type errors from runtime to compile time — catching bugs before they reach production.

---

### 🌍 Real-World Analogy

A generic class is like a **specialized container**. A `Box<T>` is a box designed to hold a specific type of item. A `Box<Apple>` only holds apples — you cannot accidentally put an orange in it. Without generics, your box is a generic crate that accepts anything — and you might reach in expecting an apple and pull out a wrench.

---

### 🔍 Deep Technical Explanation

#### Generic Classes

```java
// Generic class: T is a type parameter (placeholder for actual type)
// Convention: T = Type, E = Element, K = Key, V = Value, N = Number, R = Result
public class Box<T> {

    private T content; // T is used exactly like a real type

    public Box(T content) { this.content = content; }

    public T     get()         { return content; }
    public void  set(T value)  { this.content = value; }
    public boolean isEmpty()   { return content == null; }

    @Override
    public String toString()   { return "Box[" + content + "]"; }
}

// Multiple type parameters
public class Pair<A, B> {
    private final A first;
    private final B second;

    public Pair(A first, B second) { this.first = first; this.second = second; }
    public A getFirst()  { return first; }
    public B getSecond() { return second; }

    @Override
    public String toString() { return "(" + first + ", " + second + ")"; }

    // Static factory — type inference from arguments
    public static <X, Y> Pair<X, Y> of(X x, Y y) { return new Pair<>(x, y); }
}

class GenericClassDemo {
    public static void main(String[] args) {
        Box<String>  strBox = new Box<>("Hello");  // T = String
        Box<Integer> intBox = new Box<>(42);        // T = Integer

        String s = strBox.get();  // no cast needed — compiler knows it's String
        int    n = intBox.get();  // unboxed automatically

        // strBox.set(42);  // COMPILE ERROR — Box<String> cannot accept Integer

        Pair<String, Integer> pair = Pair.of("Alice", 30);  // diamond inference
        System.out.println(pair); // (Alice, 30)

        Box<Box<String>> nestedBox = new Box<>(strBox); // nested generics fine
        System.out.println(nestedBox.get().get()); // "Hello"
    }
}
```

#### Generic Methods

```java
public class GenericMethods {

    // Generic method — type parameter <T> declared BEFORE return type
    public static <T> T identity(T input) { return input; }

    // Generic method with multiple type parameters
    public static <K, V> java.util.Map<K, V> mapOf(K key, V value) {
        java.util.Map<K, V> map = new java.util.HashMap<>();
        map.put(key, value);
        return map;
    }

    // Generic method that works on any Comparable
    public static <T extends Comparable<T>> T max(T a, T b) {
        return a.compareTo(b) >= 0 ? a : b;  // bounded type parameter
    }

    // Generic method — swap array elements
    public static <T> void swap(T[] arr, int i, int j) {
        T temp  = arr[i];
        arr[i]  = arr[j];
        arr[j]  = temp;
    }

    public static void main(String[] args) {
        String s  = identity("Hello");  // T inferred as String
        Integer n = identity(42);       // T inferred as Integer

        System.out.println(max("banana", "apple"));  // "banana" (lexicographic)
        System.out.println(max(10, 20));              // 20
        System.out.println(max(3.14, 2.71));          // 3.14

        String[] arr = {"c", "a", "b"};
        swap(arr, 0, 2);
        System.out.println(java.util.Arrays.toString(arr)); // [b, a, c]
    }
}
```

#### Bounded Type Parameters

```java
// Upper bound: T must be Number or a subclass of Number
public class NumberBox<T extends Number> {
    private T value;

    public NumberBox(T value) { this.value = value; }

    // Because T extends Number, we can call Number methods
    public double doubleValue() { return value.doubleValue(); }

    // Multiple bounds: T must extend Number AND implement Comparable
    // Syntax: <T extends Number & Comparable<T>>
}

// Usage
NumberBox<Integer> intBox    = new NumberBox<>(42);   // Integer extends Number ✓
NumberBox<Double>  dblBox    = new NumberBox<>(3.14); // Double extends Number ✓
// NumberBox<String> strBox  = new NumberBox<>("x");  // COMPILE ERROR: String not a Number
```

#### Wildcards — The Three Forms

```java
import java.util.*;

public class WildcardDemo {

    // ── 1. UNBOUNDED WILDCARD: <?> ─────────────────────────────────────
    // "a list of some unknown type"
    // Can READ as Object; CANNOT WRITE (except null)
    // Use when: you only need to call methods available on Object
    static void printAll(List<?> list) {
        for (Object item : list) {      // item is Object — safe to read
            System.out.println(item);
        }
        // list.add("x");  // COMPILE ERROR — type unknown; cannot add safely
    }

    // ── 2. UPPER BOUNDED WILDCARD: <? extends T> ──────────────────────
    // "a list of some type that IS-A T"
    // Can READ as T (or parent of T); CANNOT WRITE (except null)
    // Use when: reading/consuming from the structure
    // Mnemonic: "extends" → producer → you get items OUT (Producer Extends)
    static double sumNumbers(List<? extends Number> numbers) {
        double sum = 0;
        for (Number n : numbers) {   // safe: every element IS-A Number
            sum += n.doubleValue();
        }
        // numbers.add(3.14);  // COMPILE ERROR — could be List<Integer>; 3.14 not Integer
        return sum;
    }

    // ── 3. LOWER BOUNDED WILDCARD: <? super T> ────────────────────────
    // "a list of some type that is a supertype of T"
    // Can WRITE T (and subtypes of T); READ only as Object
    // Use when: writing/producing into the structure
    // Mnemonic: "super" → consumer → you put items IN (Consumer Super)
    static void addIntegers(List<? super Integer> list) {
        list.add(1);    // safe: Integer IS-A (? super Integer)
        list.add(2);
        list.add(3);
        // Integer x = list.get(0);  // COMPILE ERROR — type is unknown supertype; cast needed
        Object o = list.get(0);      // only Object-typed read is safe
    }

    // PECS Principle: Producer Extends, Consumer Super
    // If you read from a collection → use <? extends T>
    // If you write to a collection  → use <? super T>
    // If you both read and write    → use exact type T (no wildcard)

    public static void main(String[] args) {
        // Unbounded
        printAll(List.of("a", "b", "c"));
        printAll(List.of(1, 2, 3));

        // Upper bounded
        System.out.println(sumNumbers(List.of(1, 2, 3)));         // 6.0 (List<Integer>)
        System.out.println(sumNumbers(List.of(1.5, 2.5, 3.0)));   // 7.0 (List<Double>)

        // Lower bounded
        List<Number> numbers = new ArrayList<>();
        addIntegers(numbers);        // Number is a supertype of Integer ✓
        System.out.println(numbers); // [1, 2, 3]

        List<Object> objects = new ArrayList<>();
        addIntegers(objects);        // Object is a supertype of Integer ✓
        System.out.println(objects); // [1, 2, 3]
    }
}
```

#### Type Erasure — The Critical JVM Reality

```java
// TYPE ERASURE: Generics exist only at compile time.
// At runtime, ALL type parameters are erased — replaced by their bound (or Object).

// Compile-time view:
Box<String>  stringBox  = new Box<>("Hello");
Box<Integer> integerBox = new Box<>(42);

// Runtime view (after erasure):
Box stringBox  = new Box("Hello");  // T erased → Object
Box integerBox = new Box(42);       // T erased → Object

// PROOF: both have the same runtime class
System.out.println(new Box<String>("x").getClass() == new Box<Integer>(1).getClass()); // true!
// They are BOTH just 'Box' at runtime

// CONSEQUENCES OF TYPE ERASURE:
// 1. Cannot use 'new T()' — type unknown at runtime
//    class Container<T> { T create() { return new T(); } }  // COMPILE ERROR
//    Fix: pass Class<T> and use reflection: clazz.getDeclaredConstructor().newInstance()

// 2. Cannot use 'T.class' or 'instanceof T'
//    if (obj instanceof T) { }  // COMPILE ERROR
//    Fix: pass Class<T> and use: clazz.isInstance(obj)

// 3. Cannot create generic arrays directly
//    T[] arr = new T[10];   // COMPILE ERROR
//    Fix: (T[]) new Object[10]  — with @SuppressWarnings("unchecked")

// 4. Heap pollution — when unchecked casts lead to wrong runtime types
//    (mixing raw types with generics can cause ClassCastException at surprising locations)

// BRIDGE METHODS — how the compiler preserves polymorphism after erasure:
class StringBox extends Box<String> {
    @Override
    public String get() { return super.get().toUpperCase(); }
    // Compiler generates a BRIDGE METHOD:
    // public Object get() { return (Object) this.get(); }  // synthetic bridge
    // This satisfies the erased Box.get() signature while delegating to the real override
}
```

---

### ⚠️ Common Mistakes

1. **Using raw types:** `List list = new ArrayList()` — bypasses all compile-time checking. Always parameterize.
2. **PECS violation:** Using `<? extends T>` when you need to write (compiler prevents it), or `<? super T>` when you need to read typed values.
3. **`instanceof` with parameterized type:** `if (obj instanceof List<String>)` — compile warning; the `<String>` part is erased at runtime. Use `instanceof List<?>`.
4. **Creating generic arrays:** `new T[10]` is illegal. Use `(T[]) new Object[10]` with `@SuppressWarnings("unchecked")` or use `ArrayList<T>`.

---

### 🎯 Best Practices

1. **Always parameterize generic types** — never use raw types in new code.
2. **Apply PECS** for API design: methods reading from a collection take `<? extends T>`; methods writing take `<? super T>`.
3. **Prefer bounded wildcards in public APIs** to maximize flexibility for callers.
4. **Document type parameter constraints** with Javadoc `@param <T>`.

---

### ❓ Interview Q&A

**Q1: What is type erasure and what are its consequences?**
> Type erasure is the JVM mechanism by which generic type parameters are removed at compile time — replaced by their bounds or `Object`. At runtime, `List<String>` and `List<Integer>` are both just `List`. Consequences: cannot use `instanceof` with parameterized types, cannot create `new T[]` arrays, cannot use `T.class`, and two methods differing only in their generic type parameter are considered the same signature (cannot overload on generic type alone).

**Q2: What is the PECS principle?**
> Producer Extends, Consumer Super. If a generic parameter is read from (produces values), use `<? extends T>` (upper bound). If it is written to (consumes values), use `<? super T>` (lower bound). If both read and write, use exact type `T`. Example: `Collections.copy(List<? super T> dest, List<? extends T> src)` — `dest` consumes (super), `src` produces (extends).

**Q3: What is the difference between `<?>`, `<? extends T>`, and `<? super T>`?**
> `<?>` (unbounded): unknown type; read as `Object`; write nothing. `<? extends T>` (upper bounded): some subtype of T; read as T; write nothing (type unknown precisely). `<? super T>` (lower bounded): some supertype of T; write T and subtypes; read only as Object.

---

## 4.6 Enum – Advanced Usage as OOP Type

### 📖 Definition

An **enum** (enumeration) in Java is a special class type whose instances are a fixed, compile-time set of named constants. Java enums are full-fledged OOP citizens — they can have fields, constructors, methods, implement interfaces, and even have per-constant method overrides.

---

### 🌍 Real-World Analogy

The days of the week are an enum: Monday through Sunday — a fixed, exhaustive, named set. You can ask "how many working hours does Monday have?" (per-constant behavior). You can say "all days have a name" (common method). The set never changes — no new days are added.

---

### 🔍 Deep Technical Explanation

```java
// BASIC ENUM — each constant is a public static final instance of Planet
public enum Planet {

    // Constants defined first — each calls the constructor below
    MERCURY(3.303e+23, 2.4397e6),
    VENUS  (4.869e+24, 6.0518e6),
    EARTH  (5.976e+24, 6.37814e6),
    MARS   (6.421e+23, 3.3972e6);

    // INSTANCE FIELDS — each constant has its own values
    private final double mass;    // in kilograms
    private final double radius;  // in meters

    // CONSTRUCTOR — always private (or package-private); cannot be public
    Planet(double mass, double radius) {
        this.mass   = mass;
        this.radius = radius;
    }

    // INSTANCE METHODS — available on all constants
    static final double G = 6.67300E-11;

    double surfaceGravity() {
        return G * mass / (radius * radius);
    }

    double surfaceWeight(double otherMass) {
        return otherMass * surfaceGravity();
    }

    // GETTERS
    public double getMass()   { return mass; }
    public double getRadius() { return radius; }
}

// ENUM WITH ABSTRACT METHOD — per-constant behavior (Strategy pattern built in)
public enum Operation {

    PLUS("+") {
        @Override
        public double apply(double x, double y) { return x + y; }
    },
    MINUS("-") {
        @Override
        public double apply(double x, double y) { return x - y; }
    },
    TIMES("*") {
        @Override
        public double apply(double x, double y) { return x * y; }
    },
    DIVIDE("/") {
        @Override
        public double apply(double x, double y) {
            if (y == 0) throw new ArithmeticException("Division by zero");
            return x / y;
        }
    };

    private final String symbol;

    Operation(String symbol) { this.symbol = symbol; }

    // Abstract method — each constant MUST override it
    public abstract double apply(double x, double y);

    public String getSymbol() { return symbol; }

    @Override
    public String toString() { return symbol; }

    // Static lookup by symbol — efficient reverse mapping
    private static final java.util.Map<String, Operation> BY_SYMBOL;
    static {
        BY_SYMBOL = new java.util.HashMap<>();
        for (Operation op : values()) {
            BY_SYMBOL.put(op.symbol, op);
        }
    }

    public static Operation fromSymbol(String symbol) {
        Operation op = BY_SYMBOL.get(symbol);
        if (op == null) throw new IllegalArgumentException("Unknown symbol: " + symbol);
        return op;
    }
}

// ENUM IMPLEMENTING INTERFACE
public interface Describable { String describe(); }

public enum Season implements Describable {
    SPRING {
        @Override public String describe() { return "Warm and blooming"; }
    },
    SUMMER {
        @Override public String describe() { return "Hot and sunny"; }
    },
    AUTUMN {
        @Override public String describe() { return "Cool and colorful"; }
    },
    WINTER {
        @Override public String describe() { return "Cold and snowy"; }
    };

    // Enum can have common interface method with default behavior
    // OR force each constant to implement (shown above)
}

// FULL DEMO
public class EnumDemo {
    public static void main(String[] args) {

        // Planet enum
        double earthWeight = 75.0; // kg
        double mass = earthWeight / Planet.EARTH.surfaceGravity();

        for (Planet p : Planet.values()) { // values() returns all constants in order
            System.out.printf("Weight on %-8s: %6.2f%n",
                p, p.surfaceWeight(mass));
        }

        // Operation enum
        double x = 10, y = 3;
        for (Operation op : Operation.values()) {
            System.out.printf("%.1f %s %.1f = %.2f%n", x, op, y, op.apply(x, y));
        }

        // Enum methods
        System.out.println(Operation.fromSymbol("+")); // PLUS

        // Built-in enum methods
        Planet earth = Planet.EARTH;
        System.out.println(earth.name());     // "EARTH"
        System.out.println(earth.ordinal());  // 2 (0-based position)
        System.out.println(Planet.valueOf("MARS")); // MARS

        // Enum in switch (exhaustive — compiler can verify)
        Season s = Season.SUMMER;
        String activity = switch (s) {
            case SPRING -> "Plant flowers";
            case SUMMER -> "Go swimming";
            case AUTUMN -> "Harvest crops";
            case WINTER -> "Build snowmen";
        };
        System.out.println(activity); // "Go swimming"

        // EnumSet — efficient set for enum constants
        java.util.EnumSet<Planet> innerPlanets =
            java.util.EnumSet.of(Planet.MERCURY, Planet.VENUS, Planet.EARTH, Planet.MARS);
        System.out.println(innerPlanets); // [MERCURY, VENUS, EARTH, MARS]

        // EnumMap — efficient map with enum keys
        java.util.EnumMap<Season, String> activities = new java.util.EnumMap<>(Season.class);
        activities.put(Season.SUMMER, "Swimming");
        activities.put(Season.WINTER, "Skiing");
        System.out.println(activities); // {SUMMER=Swimming, WINTER=Skiing}
    }
}
```

---

### ⚠️ Common Mistakes

1. **Using `==` vs `.equals()` for enums:** Both work correctly for enums (since each constant is a singleton), but `==` is preferred — it's null-safe and communicates identity comparison.
2. **Relying on `ordinal()` for persistence:** Ordinal values change if you reorder constants. Persist by `name()` or a stable `code` field instead.
3. **Putting business logic directly in an enum that should be in a service:** Enums should express values and simple state-based behavior. Complex orchestration belongs in services.

---

## 4.7 Records (Java 16) – Immutable Data Classes

### 📖 Definition

A **record** is a special, restricted class in Java 16+ designed for **immutable data carriers**. A record declaration automatically generates: a canonical constructor, private final fields, public accessor methods (not `getX()` but `x()`), `equals()`, `hashCode()`, and `toString()` — all from the record's component list.

---

### 💡 Why It Exists

Writing a pure data class in Java required enormous boilerplate: private final fields, a constructor, getters, `equals()`, `hashCode()`, `toString()`. A 10-field DTO needed ~80 lines of code. Records reduce this to one line — without Lombok or code generation.

---

### 🌍 Real-World Analogy

A record is like a **stamped passport entry**: name, date of birth, nationality — fixed, immutable, can't be changed after stamping. The passport system auto-generates a unique ID (`hashCode`), a human-readable summary (`toString`), and equality rules (`equals`) from those components. You declare the components; the system handles the plumbing.

---

### 🔍 Deep Technical Explanation

```java
// BASIC RECORD — one line replaces ~50 lines of boilerplate
public record Point(double x, double y) {
    // Auto-generated by compiler:
    // - private final double x;
    // - private final double y;
    // - public Point(double x, double y) { this.x = x; this.y = y; }
    // - public double x() { return x; }   // NOTE: x(), NOT getX()
    // - public double y() { return y; }
    // - public boolean equals(Object o) { ... component-wise equality }
    // - public int hashCode() { ... component-based hash }
    // - public String toString() { return "Point[x=..., y=...]"; }
}

// RECORD WITH VALIDATION — compact canonical constructor
public record BankTransfer(String fromAccount, String toAccount, double amount) {

    // COMPACT CANONICAL CONSTRUCTOR — no parameter list; 'this.x = x' happens automatically
    // Used to validate/normalize components
    public BankTransfer {
        // 'this.fromAccount = fromAccount' etc. is inserted AFTER this block
        if (fromAccount == null || fromAccount.isBlank())
            throw new IllegalArgumentException("fromAccount required");
        if (toAccount == null || toAccount.isBlank())
            throw new IllegalArgumentException("toAccount required");
        if (amount <= 0)
            throw new IllegalArgumentException("Amount must be positive: " + amount);
        if (fromAccount.equals(toAccount))
            throw new IllegalArgumentException("Cannot transfer to same account");

        // Can normalize too:
        fromAccount = fromAccount.trim().toUpperCase(); // reassigning param (before auto-assign)
        toAccount   = toAccount.trim().toUpperCase();
    }

    // INSTANCE METHODS — records can have regular instance methods
    public boolean isLargeTransfer() { return amount > 10_000; }

    public BankTransfer withAmount(double newAmount) {
        return new BankTransfer(fromAccount, toAccount, newAmount); // immutable "update"
    }

    // STATIC METHODS — also fine in records
    public static BankTransfer domestic(String from, String to, double amount) {
        return new BankTransfer(from, to, amount);
    }
}

// RECORD IMPLEMENTING INTERFACE
public interface Printable {
    void print();
}

public record Employee(int id, String name, String department) implements Printable {

    // Override auto-generated toString for custom format
    @Override
    public String toString() {
        return String.format("Employee{id=%d, name='%s', dept='%s'}", id, name, department);
    }

    @Override
    public void print() {
        System.out.println(this); // uses toString above
    }
}

// GENERIC RECORD (Java 16+)
public record Result<T>(T value, String errorMessage) {

    // Static factories for success/failure — clean API
    public static <T> Result<T> success(T value) {
        return new Result<>(value, null);
    }

    public static <T> Result<T> failure(String error) {
        return new Result<>(null, error);
    }

    public boolean isSuccess() { return errorMessage == null; }
    public boolean isFailure() { return errorMessage != null; }

    public T getOrThrow() {
        if (isFailure()) throw new RuntimeException(errorMessage);
        return value;
    }
}

// DEMO
public class RecordDemo {
    public static void main(String[] args) {

        // Basic record usage
        Point p1 = new Point(3.0, 4.0);
        Point p2 = new Point(3.0, 4.0);
        Point p3 = new Point(1.0, 2.0);

        System.out.println(p1.x());          // 3.0  — accessor: x(), NOT getX()
        System.out.println(p1.y());          // 4.0
        System.out.println(p1);              // Point[x=3.0, y=4.0]
        System.out.println(p1.equals(p2));   // true  — component-wise equality
        System.out.println(p1.equals(p3));   // false
        System.out.println(p1.hashCode() == p2.hashCode()); // true (equal objects → same hash)

        // Immutability — no setters; cannot change fields
        // p1.x = 5.0;  // COMPILE ERROR — field is private final

        // BankTransfer with validation
        try {
            BankTransfer t1 = new BankTransfer("ACC001", "ACC002", 500.0);
            System.out.println(t1);             // BankTransfer[fromAccount=ACC001, ...]
            System.out.println(t1.isLargeTransfer()); // false

            BankTransfer t2 = t1.withAmount(15000.0);
            System.out.println(t2.isLargeTransfer()); // true

            new BankTransfer("", "ACC002", 100); // throws IllegalArgumentException
        } catch (IllegalArgumentException e) {
            System.out.println("Validation failed: " + e.getMessage());
        }

        // Result monad-like usage
        Result<Integer> ok  = Result.success(42);
        Result<Integer> err = Result.failure("Not found");

        System.out.println(ok.isSuccess());     // true
        System.out.println(ok.getOrThrow());    // 42
        System.out.println(err.isFailure());    // true

        // Records in collections and switch
        java.util.List<Point> points = java.util.List.of(
            new Point(0,0), new Point(1,1), new Point(2,2));

        points.stream()
            .filter(p -> p.x() > 0)
            .map(p -> new Point(p.x() * 2, p.y() * 2))
            .forEach(System.out::println);
        // Point[x=2.0, y=2.0]
        // Point[x=4.0, y=4.0]
    }
}
```

#### Records vs POJOs vs Lombok

| Dimension | Traditional POJO | Lombok `@Value` | Record (Java 16+) |
|-----------|-----------------|-----------------|-------------------|
| Boilerplate | Maximum | Minimal (annotation) | Zero |
| Immutability | Optional | Enforced | Enforced |
| Inheritance | Can extend | Can extend | Cannot extend (implicitly final) |
| Custom logic | Full freedom | Full freedom | Via compact constructor + methods |
| Accessor naming | `getX()` | `getX()` | `x()` |
| Build dependency | None | Lombok required | None (JDK built-in) |
| Reflection | Standard | Standard | Supports `RecordComponent` |
| Serialization | Standard | Standard | Standard (with `Serializable`) |

---

### ⚠️ Common Mistakes

1. **Accessing with `getX()` instead of `x()`:** Records use `x()`, not `getX()`. This breaks frameworks that expect JavaBean convention — requires custom configuration in Jackson/JPA.
2. **Using records for mutable data:** Records are inherently immutable. If you need to change a field after creation, use a regular class.
3. **Trying to extend a record:** Records are implicitly `final` — cannot be subclassed. They can implement interfaces.
4. **Using records with JPA/Hibernate directly as entities:** JPA requires mutable entities with no-arg constructors. Records are incompatible with JPA entity semantics — use them for DTOs/value objects instead.

---

## 4.8 Sealed Classes (Java 17) – Restricted Inheritance

### 📖 Definition

A **sealed class** restricts which classes may extend it using a `permits` clause. Combined with `final`, `sealed`, and `non-sealed` subclass modifiers, sealed classes create **closed, known, exhaustive hierarchies** that the compiler can reason about completely.

*(Sealed interfaces were covered in §3.9. This section focuses on sealed **classes** with the same depth.)*

---

### 🔍 Deep Technical Explanation

```java
// SEALED CLASS — controls the inheritance hierarchy
public sealed class JsonValue permits JsonString, JsonNumber, JsonBoolean, JsonNull, JsonArray, JsonObject {

    // Base class provides common structure
    public abstract String toJsonString();

    @Override
    public String toString() { return toJsonString(); }
}

// PERMITTED SUBCLASSES — each must be final, sealed, or non-sealed

public final class JsonString extends JsonValue {
    private final String value;

    public JsonString(String value) {
        this.value = java.util.Objects.requireNonNull(value, "value is null");
    }

    public String getValue() { return value; }

    @Override
    public String toJsonString() {
        return "\"" + value.replace("\"", "\\\"") + "\"";
    }
}

public final class JsonNumber extends JsonValue {
    private final double value;

    public JsonNumber(double value) { this.value = value; }

    public double getValue() { return value; }

    @Override
    public String toJsonString() {
        return value == Math.floor(value) ? String.valueOf((long)value) : String.valueOf(value);
    }
}

public final class JsonBoolean extends JsonValue {
    public static final JsonBoolean TRUE  = new JsonBoolean(true);
    public static final JsonBoolean FALSE = new JsonBoolean(false);

    private final boolean value;
    private JsonBoolean(boolean value) { this.value = value; }

    public boolean getValue() { return value; }

    @Override
    public String toJsonString() { return String.valueOf(value); }
}

public final class JsonNull extends JsonValue {
    public static final JsonNull INSTANCE = new JsonNull();
    private JsonNull() { }

    @Override
    public String toJsonString() { return "null"; }
}

public final class JsonArray extends JsonValue {
    private final java.util.List<JsonValue> elements;

    public JsonArray(java.util.List<JsonValue> elements) {
        this.elements = java.util.List.copyOf(elements);
    }

    public java.util.List<JsonValue> getElements() { return elements; }

    @Override
    public String toJsonString() {
        return "[" + elements.stream()
            .map(JsonValue::toJsonString)
            .collect(java.util.stream.Collectors.joining(", ")) + "]";
    }
}

public final class JsonObject extends JsonValue {
    private final java.util.Map<String, JsonValue> fields;

    public JsonObject(java.util.Map<String, JsonValue> fields) {
        this.fields = java.util.Map.copyOf(fields);
    }

    public java.util.Map<String, JsonValue> getFields() { return fields; }

    @Override
    public String toJsonString() {
        return "{" + fields.entrySet().stream()
            .map(e -> "\"" + e.getKey() + "\": " + e.getValue().toJsonString())
            .collect(java.util.stream.Collectors.joining(", ")) + "}";
    }
}

// EXHAUSTIVE SWITCH — works because hierarchy is sealed and known
public class JsonProcessor {

    public static Object extractValue(JsonValue value) {
        return switch (value) {
            case JsonString  s -> s.getValue();
            case JsonNumber  n -> n.getValue();
            case JsonBoolean b -> b.getValue();
            case JsonNull    n -> null;
            case JsonArray   a -> a.getElements().stream()
                                   .map(JsonProcessor::extractValue)
                                   .collect(java.util.stream.Collectors.toList());
            case JsonObject  o -> o.getFields();
            // No 'default' needed — compiler knows all JsonValue subtypes are listed
        };
    }

    public static void main(String[] args) {
        // Build a JSON object programmatically
        java.util.Map<String, JsonValue> personMap = new java.util.LinkedHashMap<>();
        personMap.put("name",    new JsonString("Alice"));
        personMap.put("age",     new JsonNumber(30));
        personMap.put("active",  JsonBoolean.TRUE);
        personMap.put("address", JsonNull.INSTANCE);
        personMap.put("scores",  new JsonArray(java.util.List.of(
            new JsonNumber(95), new JsonNumber(87), new JsonNumber(92)
        )));

        JsonObject person = new JsonObject(personMap);
        System.out.println(person.toJsonString());
        // {"name": "Alice", "age": 30, "active": true, "address": null, "scores": [95, 87, 92]}

        // Extract values
        System.out.println(extractValue(new JsonString("Hello")));  // Hello
        System.out.println(extractValue(new JsonNumber(42)));       // 42.0
    }
}
```

---

### ❓ Interview Q&A

**Q1: What is the difference between `final`, `sealed`, and `non-sealed` in a sealed hierarchy?**
> `final`: the class cannot be extended at all — the hierarchy ends here. `sealed`: the class can be extended, but only by the classes listed in its own `permits` clause. `non-sealed`: re-opens the class to unrestricted extension — any class may extend it. Every permitted subclass must declare one of these three modifiers.

**Q2: What is the main benefit of sealed classes?**
> Exhaustiveness guarantees in pattern matching. When a `switch` expression operates on a sealed type, the compiler knows the complete set of possible subtypes. It can verify that all cases are handled — no `default` case needed. Adding a new permitted subtype causes existing `switch` expressions to fail compilation, forcing developers to handle the new case.

---

## 4.9 Pattern Matching `instanceof` (Java 16+)

### 📖 Definition

**Pattern matching for `instanceof`** (finalized in Java 16) combines the type test and cast into a single operation. If the test passes, a new **binding variable** of the target type is automatically available in scope — no explicit cast required.

---

### 🔍 Deep Technical Explanation

```java
public class PatternMatchingDeepDive {

    // CLASSIC (Pre-Java 16)
    static String describeClassic(Object obj) {
        if (obj instanceof String) {
            String s = (String) obj;      // two steps: test + cast
            return "String of length " + s.length();
        } else if (obj instanceof Integer) {
            Integer n = (Integer) obj;
            return "Integer: " + n;
        }
        return "Unknown";
    }

    // PATTERN MATCHING (Java 16+)
    static String describeModern(Object obj) {
        if (obj instanceof String s) {           // test + bind in one step
            return "String of length " + s.length(); // 's' is String here — no cast
        } else if (obj instanceof Integer n) {
            return "Integer: " + n;              // 'n' is Integer here — no cast
        }
        return "Unknown";
    }

    // SCOPE RULES — binding variable has precise scope
    static void scopeDemo(Object obj) {
        // 'str' is in scope in the TRUE branch only
        if (obj instanceof String str) {
            System.out.println(str.length()); // IN SCOPE
        }
        // str is NOT in scope here

        // With negation: 'str' is in scope in the ELSE branch
        if (!(obj instanceof String str)) {
            System.out.println("Not a string");
        } else {
            System.out.println(str.toUpperCase()); // IN SCOPE — in the else (true) branch
        }

        // Guarded pattern: binding + condition
        if (obj instanceof String str && str.length() > 5) {
            System.out.println("Long string: " + str);
            // 'str' only bound when obj IS String AND length > 5
        }
    }

    // PATTERN MATCHING IN COMPLEX TYPE HIERARCHIES
    interface Shape { double area(); }
    record Circle(double radius)          implements Shape {
        public double area() { return Math.PI * radius * radius; }
    }
    record Rectangle(double width, double height) implements Shape {
        public double area() { return width * height; }
    }
    record Triangle(double base, double height)   implements Shape {
        public double area() { return 0.5 * base * height; }
    }

    static String describeShape(Shape shape) {
        if (shape instanceof Circle c && c.radius() > 10) {
            return "Large circle r=" + c.radius();
        } else if (shape instanceof Circle c) {
            return "Small circle r=" + c.radius();
        } else if (shape instanceof Rectangle r && r.width() == r.height()) {
            return "Square side=" + r.width();
        } else if (shape instanceof Rectangle r) {
            return "Rectangle " + r.width() + "x" + r.height();
        } else if (shape instanceof Triangle t) {
            return "Triangle base=" + t.base() + " h=" + t.height();
        }
        return "Unknown shape";
    }

    public static void main(String[] args) {
        System.out.println(describeModern("Hello World")); // String of length 11
        System.out.println(describeModern(42));            // Integer: 42
        System.out.println(describeModern(3.14));          // Unknown

        System.out.println(describeShape(new Circle(15)));         // Large circle r=15.0
        System.out.println(describeShape(new Circle(5)));          // Small circle r=5.0
        System.out.println(describeShape(new Rectangle(4, 4)));    // Square side=4.0
        System.out.println(describeShape(new Rectangle(3, 5)));    // Rectangle 3.0x5.0
    }
}
```

---

## 4.10 Text Blocks (Java 15)

### 📖 Definition

A **text block** is a multi-line string literal delimited by triple quotes (`"""`). It preserves the string's natural formatting while automatically stripping incidental indentation. Finalized in Java 15.

---

### 🔍 Deep Technical Explanation

```java
public class TextBlocksDemo {

    public static void main(String[] args) {

        // ── BEFORE TEXT BLOCKS — painful escaping and concatenation ────
        String htmlOld = "<html>\n" +
                         "    <body>\n" +
                         "        <p>Hello, World!</p>\n" +
                         "    </body>\n" +
                         "</html>\n";

        // ── TEXT BLOCK — clean and readable ───────────────────────────
        // Opening """ must be followed by newline (no content on the same line)
        // Closing """ position controls indentation stripping
        String htmlNew = """
                <html>
                    <body>
                        <p>Hello, World!</p>
                    </body>
                </html>
                """; // closing """ at same indent level — strips that many spaces

        System.out.println(htmlNew.equals(htmlOld)); // true — same string content

        // ── JSON ──────────────────────────────────────────────────────
        String json = """
                {
                    "name": "Alice",
                    "age": 30,
                    "active": true,
                    "scores": [95, 87, 92]
                }
                """;

        // ── SQL ───────────────────────────────────────────────────────
        String sql = """
                SELECT e.id, e.name, d.name AS department
                FROM   employees e
                JOIN   departments d ON e.department_id = d.id
                WHERE  e.salary > 50000
                ORDER  BY e.name
                """;

        // ── EMBEDDED EXPRESSIONS (Java 21+ String Templates — preview) ─
        // In Java 15-21, use String.formatted() for interpolation
        String name = "Alice";
        int    age  = 30;
        String greeting = """
                Dear %s,
                You are %d years old.
                Welcome!
                """.formatted(name, age);
        System.out.println(greeting);

        // ── INDENTATION CONTROL ───────────────────────────────────────
        // The closing """ determines how much leading whitespace is stripped
        // Moving closing """ left → more content shows up; right → less

        String noStrip = """
                    line1
                    line2
                """; // closing """ at col 16 → strips 16 spaces from each line

        // ── ESCAPE SEQUENCES IN TEXT BLOCKS ──────────────────────────
        String withEscape = """
                line1\n\
                line2 (no newline before this — \\' suppresses line terminator)
                line3
                """;
        // \n — newline (same as always)
        // \  at end of line (line continuation) — suppresses the newline
        // \" — not needed inside text block (but allowed)
        // \s — space (prevents trailing whitespace stripping — Java 15+)

        System.out.println(json);
        System.out.println(sql);
    }
}
```

---

### ⚠️ Common Mistakes

1. **Content on the same line as opening `"""`:** `"""{"name": "Alice"}` — compile error. Opening triple quotes must be followed immediately by a newline.
2. **Misplacing the closing `"""`:** The closing `"""` position determines indentation stripping. Placing it at column 0 strips nothing; at the same indent as content strips all common leading whitespace.
3. **Trailing spaces in text blocks:** Trailing spaces on lines are stripped by default. Use `\s` escape to preserve a trailing space.

---

### 🔄 Java Version Evolution (Text Blocks)

| Version | Change |
|---------|--------|
| Java 13 | Text blocks (first preview) |
| Java 14 | Text blocks (second preview) with `\` and `\s` escapes |
| Java 15 | Text blocks finalized |

---

*End of PART 4 – ADVANCED OOP*

*Proceeding to PART 5 – EXCEPTION HANDLING.*

---

# PART 5 – EXCEPTION HANDLING

> Exception handling is not just about stopping crashes. It is about designing systems that fail gracefully, communicate errors clearly, and maintain object integrity under every condition. This part covers the full hierarchy, the checked/unchecked debate, enterprise-level exception design, and every Java feature from 7 onward.

---

## 5.1 Exception Hierarchy – Full Tree

### 📖 Definition

Every throwable entity in Java is a subclass of `java.lang.Throwable`. The hierarchy splits into **Errors** (JVM-level, irrecoverable) and **Exceptions** (application-level, often recoverable). Exceptions further split into **checked** (compiler enforces handling) and **unchecked** (runtime, no enforcement).

---

### 💡 Why It Exists

Not all problems are equal. A disk full error is different from a null pointer dereference, which is different from a network timeout. The hierarchy lets you catch exactly what you can handle, propagate what you cannot, and distinguish catastrophic JVM failures from ordinary application errors.

---

### 🔍 Full Hierarchy (Text Diagram)

```
java.lang.Throwable
├── java.lang.Error                          [UNCHECKED — do NOT catch these normally]
│   ├── java.lang.OutOfMemoryError           ← Heap exhausted
│   ├── java.lang.StackOverflowError         ← Recursion too deep
│   ├── java.lang.VirtualMachineError        ← JVM internal failure
│   ├── java.lang.AssertionError             ← assert statement failed
│   ├── java.lang.ExceptionInInitializerError← static initializer threw exception
│   └── java.lang.LinkageError
│       └── java.lang.NoClassDefFoundError  ← class found at compile-time, missing at runtime
│
└── java.lang.Exception                      [CHECKED — must handle or declare]
    ├── java.lang.RuntimeException           [UNCHECKED — subclass of Exception]
    │   ├── java.lang.NullPointerException
    │   ├── java.lang.IllegalArgumentException
    │   │   └── java.lang.NumberFormatException
    │   ├── java.lang.IllegalStateException
    │   ├── java.lang.IndexOutOfBoundsException
    │   │   ├── java.lang.ArrayIndexOutOfBoundsException
    │   │   └── java.lang.StringIndexOutOfBoundsException
    │   ├── java.lang.ClassCastException
    │   ├── java.lang.ArithmeticException    ← e.g., division by zero
    │   ├── java.lang.UnsupportedOperationException
    │   ├── java.util.NoSuchElementException
    │   ├── java.util.ConcurrentModificationException
    │   └── java.lang.NegativeArraySizeException
    │
    ├── java.io.IOException                  [CHECKED]
    │   ├── java.io.FileNotFoundException
    │   ├── java.io.EOFException
    │   └── java.net.SocketException
    │       └── java.net.ConnectException
    ├── java.sql.SQLException                [CHECKED]
    ├── java.lang.ReflectiveOperationException [CHECKED]
    │   ├── java.lang.ClassNotFoundException
    │   ├── java.lang.NoSuchMethodException
    │   └── java.lang.IllegalAccessException
    ├── java.lang.CloneNotSupportedException [CHECKED]
    └── java.lang.InterruptedException       [CHECKED]
```

---

### 🔍 Deep Technical Explanation

```java
public class ThrowableAnatomyDemo {
    public static void main(String[] args) {

        try {
            riskyMethod();
        } catch (Exception e) {
            // Every Throwable (and thus Exception) has:
            System.out.println(e.getMessage());        // short description
            System.out.println(e.getLocalizedMessage()); // locale-specific (often same)
            System.out.println(e.getClass().getName()); // fully qualified class name
            e.printStackTrace();                        // full stack trace to stderr

            // Stack trace as structured data
            StackTraceElement[] trace = e.getStackTrace();
            for (StackTraceElement frame : trace) {
                System.out.println("  at " + frame.getClassName()
                    + "." + frame.getMethodName()
                    + "(" + frame.getFileName() + ":" + frame.getLineNumber() + ")");
            }

            // Cause chain (exception chaining — covered in 5.4)
            Throwable cause = e.getCause();
            if (cause != null) {
                System.out.println("Caused by: " + cause);
            }
        }
    }

    static void riskyMethod() throws Exception {
        throw new Exception("Something went wrong");
    }
}
```

---

## 5.2 Checked vs Unchecked Exceptions

### 📖 Definition

- **Checked exceptions** extend `Exception` (but not `RuntimeException`). The compiler **forces** you to either catch them (`try-catch`) or declare them (`throws`). They represent conditions that a caller might reasonably recover from.
- **Unchecked exceptions** extend `RuntimeException` (or `Error`). The compiler does **not** require handling. They represent programming errors or conditions where recovery is not meaningful.

---

### 💡 Why the Distinction Exists

Checked exceptions are a **compile-time contract**: "This method may fail in this recoverable way — caller, you must decide how to handle it." `FileNotFoundException` is checked because the caller can reasonably deal with a missing file (try another path, create the file, display a message).

`NullPointerException` is unchecked because it represents a programming error (calling a method on null) that should be fixed in code, not handled in a `catch` block everywhere.

---

### 🔍 Deep Technical Explanation

```java
import java.io.*;
import java.nio.file.*;

public class CheckedVsUnchecked {

    // ── CHECKED EXCEPTION — compiler enforces handling ────────────────

    // Option A: CATCH IT — handle locally
    public static String readFileOption1(String path) {
        try {
            return Files.readString(Path.of(path));
        } catch (IOException e) {
            // Handle gracefully — log and return default
            System.err.println("Cannot read file: " + e.getMessage());
            return ""; // default value
        }
    }

    // Option B: DECLARE IT — propagate to caller
    public static String readFileOption2(String path) throws IOException {
        return Files.readString(Path.of(path));
        // Now the CALLER must handle IOException
    }

    // Option C: WRAP IN UNCHECKED — for framework/API contexts
    public static String readFileOption3(String path) {
        try {
            return Files.readString(Path.of(path));
        } catch (IOException e) {
            throw new RuntimeException("Failed to read file: " + path, e); // wrap + cause
        }
    }

    // ── UNCHECKED EXCEPTION — compiler does NOT require handling ──────

    // IllegalArgumentException — for invalid parameters
    public static double divide(double a, double b) {
        if (b == 0) throw new IllegalArgumentException("Divisor cannot be zero");
        return a / b;
    }

    // IllegalStateException — for invalid object state
    public static class Connection {
        private boolean open = false;

        public void open()  { this.open = true; }
        public void close() { this.open = false; }

        public String query(String sql) {
            if (!open) throw new IllegalStateException("Connection is closed. Call open() first.");
            return "Result of: " + sql;
        }
    }

    // NullPointerException — best avoided with null checks or Optional
    public static int getLength(String s) {
        if (s == null) throw new IllegalArgumentException("Input string must not be null");
        // Or Java 14+ helpful NPE: the JVM itself says which variable was null
        return s.length();
    }

    // ── WHEN TO USE CHECKED vs UNCHECKED ─────────────────────────────

    // CHECKED: use when the caller can meaningfully recover
    //   - File not found → try another location
    //   - Network timeout → retry
    //   - Database constraint violation → show user-friendly message

    // UNCHECKED: use for programming errors and invariant violations
    //   - Null passed where disallowed → fix the calling code
    //   - Invalid argument value → caller passed wrong data
    //   - Object in invalid state → caller didn't follow the API contract

    public static void main(String[] args) {
        // Checked — must handle
        System.out.println(readFileOption1("nonexistent.txt")); // ""

        // Unchecked — optional catch
        try {
            divide(10, 0); // throws IllegalArgumentException
        } catch (IllegalArgumentException e) {
            System.out.println("Caught: " + e.getMessage());
        }

        // Connection usage
        Connection conn = new Connection();
        // conn.query("SELECT 1"); // would throw IllegalStateException
        conn.open();
        System.out.println(conn.query("SELECT 1")); // works
    }
}
```

---

### ❓ Interview Q&A

**Q1: What is the difference between checked and unchecked exceptions?**
> Checked exceptions extend `Exception` (not `RuntimeException`) and require compile-time handling (catch or declare). They represent recoverable external conditions (missing file, network error). Unchecked exceptions extend `RuntimeException` or `Error` and need no declaration. They represent programming errors (`NullPointerException`, `IllegalArgumentException`) or JVM failures (`OutOfMemoryError`).

**Q2: Why do some argue against checked exceptions (the "checked exception debate")?**
> Critics argue checked exceptions break composability (every method in a call chain must declare them), encourage bad practices (catching and ignoring), and create tight coupling between a method's implementation details and its callers. Modern frameworks (Spring, Project Lombok) often wrap checked exceptions into unchecked ones. Counter-argument: checked exceptions make API contracts explicit and ensure callers think about failure modes.

---

## 5.3 Custom Exceptions – Best Practices

### 📖 Definition

A **custom exception** is a user-defined class that extends `Exception` (checked) or `RuntimeException` (unchecked) to represent a specific, meaningful error condition in your domain.

---

### 💡 Why It Exists

Generic exceptions like `RuntimeException("user not found")` carry no type information — callers cannot selectively catch specific error types. `UserNotFoundException` is unambiguous: callers can catch exactly this, leave other exceptions to propagate, and code reads like the domain.

---

### 🔍 Deep Technical Explanation

```java
// ── CHECKED CUSTOM EXCEPTION ──────────────────────────────────────────
// Extend Exception when callers should explicitly handle this condition
public class InsufficientFundsException extends Exception {

    private final double availableBalance;
    private final double requestedAmount;

    // Constructor 1: message only
    public InsufficientFundsException(String message) {
        super(message);
        this.availableBalance = 0;
        this.requestedAmount  = 0;
    }

    // Constructor 2: structured domain data — most useful for logging/debugging
    public InsufficientFundsException(double available, double requested) {
        super(String.format(
            "Insufficient funds: requested $%.2f but only $%.2f available",
            requested, available));
        this.availableBalance = available;
        this.requestedAmount  = requested;
    }

    // Constructor 3: message + cause (for exception chaining)
    public InsufficientFundsException(String message, Throwable cause) {
        super(message, cause);
        this.availableBalance = 0;
        this.requestedAmount  = 0;
    }

    // Domain-specific getters — allow callers to react with precise data
    public double getAvailableBalance() { return availableBalance; }
    public double getRequestedAmount()  { return requestedAmount; }
    public double getShortfall()        { return requestedAmount - availableBalance; }
}

// ── UNCHECKED CUSTOM EXCEPTION ────────────────────────────────────────
// Extend RuntimeException when the caller cannot reasonably recover
// or when you don't want to force callers to declare/catch
public class UserNotFoundException extends RuntimeException {

    private final String userId;

    public UserNotFoundException(String userId) {
        super("User not found: " + userId);
        this.userId = userId;
    }

    public UserNotFoundException(String userId, Throwable cause) {
        super("User not found: " + userId, cause);
        this.userId = userId;
    }

    public String getUserId() { return userId; }
}

// ── EXCEPTION HIERARCHY DESIGN — domain-specific tree ─────────────────
// Good practice: create a base exception for your domain/module
// All domain exceptions extend it — callers can catch the base or specifics

public class PaymentException extends RuntimeException {
    private final String errorCode;

    public PaymentException(String errorCode, String message) {
        super(message);
        this.errorCode = errorCode;
    }

    public PaymentException(String errorCode, String message, Throwable cause) {
        super(message, cause);
        this.errorCode = errorCode;
    }

    public String getErrorCode() { return errorCode; }
}

public class PaymentDeclinedException extends PaymentException {
    private final String declineReason;

    public PaymentDeclinedException(String reason) {
        super("PAYMENT_DECLINED", "Payment declined: " + reason);
        this.declineReason = reason;
    }

    public String getDeclineReason() { return declineReason; }
}

public class PaymentGatewayException extends PaymentException {
    public PaymentGatewayException(String message, Throwable cause) {
        super("GATEWAY_ERROR", message, cause);
    }
}

// ── USING CUSTOM EXCEPTIONS ───────────────────────────────────────────
public class PaymentService {

    public void processPayment(String accountId, double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Payment amount must be positive: " + amount);
        }

        BankAccount account = findAccount(accountId);

        try {
            account.withdraw(amount);
        } catch (InsufficientFundsException e) {
            // Convert checked to domain unchecked, preserving cause
            throw new PaymentDeclinedException(
                String.format("Insufficient funds (shortfall: $%.2f)", e.getShortfall()));
        } catch (Exception e) {
            throw new PaymentGatewayException("Payment processing failed for: " + accountId, e);
        }
    }

    private BankAccount findAccount(String id) {
        if (id == null || id.isBlank()) throw new UserNotFoundException(id);
        return new BankAccount(id, 1000.0);
    }
}

// Placeholder classes for compilation
class BankAccount {
    private final String id;
    private double balance;

    BankAccount(String id, double balance) { this.id = id; this.balance = balance; }

    void withdraw(double amount) throws InsufficientFundsException {
        if (amount > balance) throw new InsufficientFundsException(balance, amount);
        balance -= amount;
    }
}
```

---

### ⚠️ Common Mistakes

1. **Extending `Exception` for everything:** If callers can't meaningfully recover, use `RuntimeException`. Checked exceptions that callers always `catch (Exception e) {}` ignore are worse than unchecked ones.
2. **No-arg constructor only:** Always provide constructors for `(String message)`, `(String message, Throwable cause)`, and `(Throwable cause)` — matches the standard `Exception` API.
3. **Losing the cause:** Wrapping an exception without `super(message, cause)` loses the original stack trace — makes debugging much harder.
4. **Catching `Throwable` or `Exception` too broadly:** `catch (Exception e)` swallows everything, including `OutOfMemoryError` propagated up through `RuntimeException`. Be specific.

---

## 5.4 Exception Chaining

### 📖 Definition

**Exception chaining** (or wrapping) is the practice of catching one exception and throwing a new one with the original as its **cause** — preserving the full diagnostic chain of what happened and why. Introduced in Java 1.4.

---

### 🔍 Deep Technical Explanation

```java
import java.io.*;
import java.sql.*;

public class ExceptionChainingDemo {

    // MULTI-LAYER SYSTEM: Controller → Service → Repository → Database

    // Layer 3: Database layer (low-level)
    static void executeQuery(String sql) throws SQLException {
        // Simulates a DB failure
        throw new SQLException("Connection refused to host: db.internal", "08001", 1234);
    }

    // Layer 2: Repository layer (wraps DB exception into domain exception)
    static String findUserById(int id) {
        try {
            executeQuery("SELECT * FROM users WHERE id = " + id);
            return "user data";
        } catch (SQLException e) {
            // CHAIN: wrap SQLException → domain exception, preserving cause
            throw new UserNotFoundException(String.valueOf(id), e);
            // UserNotFoundException.getCause() → SQLException
            // SQL exception is NOT silently swallowed — it's accessible via getCause()
        }
    }

    // Layer 1: Service layer (adds more context)
    static String getUserProfile(int userId) {
        try {
            String user = findUserById(userId);
            return "Profile: " + user;
        } catch (UserNotFoundException e) {
            // Re-chain at the service level
            RuntimeException serviceEx = new RuntimeException(
                "Failed to load profile for user " + userId, e);
            throw serviceEx;
        }
    }

    public static void main(String[] args) {
        try {
            getUserProfile(42);
        } catch (RuntimeException e) {
            // Print the FULL chain
            System.out.println("Top-level exception: " + e.getMessage());

            Throwable cause = e.getCause();
            int depth = 1;
            while (cause != null) {
                System.out.println("  Caused by [" + depth + "]: "
                    + cause.getClass().getSimpleName() + ": " + cause.getMessage());
                cause = cause.getCause();
                depth++;
            }

            // Full stack trace with causes:
            e.printStackTrace();
            // Output shows:
            // RuntimeException: Failed to load profile for user 42
            //   Caused by: UserNotFoundException: User not found: 42
            //     Caused by: SQLException: Connection refused to host: db.internal
        }
    }

    // ── initCause() vs constructor parameter ──────────────────────────
    static void initCauseStyle() {
        try {
            throw new IOException("Low level");
        } catch (IOException e) {
            RuntimeException wrapper = new RuntimeException("High level");
            wrapper.initCause(e);    // alternative to super(message, cause)
            // Use initCause() when the cause is known AFTER construction
            throw wrapper;
        }
    }

    // ── addSuppressed() — for resources closed during exception ───────
    // (Used internally by try-with-resources — see Section 5.5)
    static void suppressedDemo() {
        Exception primary = new RuntimeException("Primary failure");
        Exception suppressed = new RuntimeException("Suppressed during cleanup");

        primary.addSuppressed(suppressed);  // attach to primary

        for (Throwable s : primary.getSuppressed()) {
            System.out.println("Suppressed: " + s.getMessage());
        }
    }
}
```

---

### 🎯 Best Practices

1. **Always chain exceptions** when wrapping. Never `throw new ServiceException("failed")` without `cause` — the original stack trace is invaluable for debugging.
2. **Use `addSuppressed`** when multiple exceptions occur (e.g., primary operation fails AND resource close fails). `try-with-resources` does this automatically.
3. **Log the chain, not just the message.** `log.error("Failed", e)` vs `log.error(e.getMessage())` — the first logs the full chain; the second loses it.

---

## 5.5 Try-With-Resources (Java 7)

### 📖 Definition

**Try-with-resources** is a `try` statement that declares one or more resources in its header. A **resource** is any object that implements `AutoCloseable` (or `Closeable`). Resources are guaranteed to be closed when the block exits — whether normally, by exception, or by `return`.

---

### 💡 Why It Exists

Before Java 7, resource management required `finally` blocks — verbose, error-prone, and incorrect when both the `try` and `finally` blocks threw exceptions (the `finally` exception silently swallowed the original).

---

### 🔍 Deep Technical Explanation

```java
import java.io.*;
import java.sql.*;

public class TryWithResourcesDeepDive {

    // ── BEFORE Java 7 — verbose and buggy ─────────────────────────────
    static String readFileBefore(String path) throws IOException {
        BufferedReader reader = null;
        try {
            reader = new BufferedReader(new FileReader(path));
            return reader.readLine();
        } finally {
            if (reader != null) {
                try {
                    reader.close(); // close can ALSO throw IOException
                    // If both try AND finally throw, finally's exception WINS
                    // and the original exception is SILENTLY LOST — the original bug
                } catch (IOException closeEx) {
                    // Have to decide: log? re-throw? swallow?
                    // Any choice is awkward
                }
            }
        }
    }

    // ── AFTER Java 7 — clean and correct ──────────────────────────────
    static String readFileAfter(String path) throws IOException {
        // Resources declared in try header — MUST implement AutoCloseable
        try (BufferedReader reader = new BufferedReader(new FileReader(path))) {
            return reader.readLine();
            // reader.close() called automatically at end of try block
            // No finally needed; no null check needed
        }
        // If both try body AND close() throw:
        // → original exception propagates
        // → close() exception is SUPPRESSED (attached via addSuppressed, not lost!)
    }

    // ── MULTIPLE RESOURCES — closed in REVERSE order of declaration ────
    static void copyFile(String src, String dst) throws IOException {
        // reader closed AFTER writer (reverse declaration order)
        try (InputStream  in  = new FileInputStream(src);
             OutputStream out = new FileOutputStream(dst)) {

            byte[] buffer = new byte[8192];
            int    bytesRead;
            while ((bytesRead = in.read(buffer)) != -1) {
                out.write(buffer, 0, bytesRead);
            }
        } // out.close() first, then in.close()
    }

    // ── JDBC — multiple resources, all auto-closed ─────────────────────
    static void queryDatabase(Connection conn, int userId) throws SQLException {
        try (PreparedStatement stmt = conn.prepareStatement(
                "SELECT name, email FROM users WHERE id = ?");
             ) {
            stmt.setInt(1, userId);
            try (ResultSet rs = stmt.executeQuery()) {
                while (rs.next()) {
                    System.out.println(rs.getString("name") + " / " + rs.getString("email"));
                }
            } // rs closed here
        } // stmt closed here
        // conn is NOT in the try-with-resources — caller manages it
    }

    // ── CUSTOM AutoCloseable resource ─────────────────────────────────
    static class DatabaseTransaction implements AutoCloseable {
        private final Connection conn;
        private boolean committed = false;

        DatabaseTransaction(Connection conn) throws SQLException {
            this.conn = conn;
            conn.setAutoCommit(false);
            System.out.println("[TX] Started");
        }

        public void commit() throws SQLException {
            conn.commit();
            committed = true;
            System.out.println("[TX] Committed");
        }

        @Override
        public void close() throws SQLException {
            if (!committed) {
                conn.rollback();
                System.out.println("[TX] Rolled back (not committed)");
            }
            conn.setAutoCommit(true);
        }
    }

    // ── SUPPRESSED EXCEPTIONS — what happens when both try AND close() throw ──
    static class BrokenResource implements AutoCloseable {
        public void doWork() { throw new RuntimeException("Work failed"); }

        @Override
        public void close() { throw new RuntimeException("Close also failed"); }
    }

    static void suppressedDemo() {
        try (BrokenResource r = new BrokenResource()) {
            r.doWork();  // throws RuntimeException("Work failed")
            // close() is called automatically — also throws RuntimeException("Close also failed")
        } catch (RuntimeException e) {
            System.out.println("Primary:    " + e.getMessage()); // "Work failed"
            for (Throwable s : e.getSuppressed()) {
                System.out.println("Suppressed: " + s.getMessage()); // "Close also failed"
            }
            // Original exception preserved; close() exception not lost, just suppressed
        }
    }

    // ── Java 9+: effectively-final variables in try-with-resources ─────
    static void java9Style() throws IOException {
        BufferedReader reader = new BufferedReader(new StringReader("hello"));
        // 'reader' is effectively final — can be used directly (Java 9+)
        try (reader) {          // no redeclaration needed
            System.out.println(reader.readLine());
        }
        // Before Java 9, had to write: try (BufferedReader r = reader)
    }

    public static void main(String[] args) {
        suppressedDemo();

        try {
            java9Style();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

---

### ⚠️ Common Mistakes

1. **`close()` throws silently losing the primary exception (pre-Java 7):** The `finally` pattern has this bug. Try-with-resources solves it with `addSuppressed`.
2. **Declaring a resource outside the try header (Java 8 and below):** `InputStream in = ...; try (in)` is only valid from Java 9+. In Java 8, must redeclare inside: `try (InputStream in2 = in)`.
3. **Putting non-AutoCloseable objects in try-with-resources:** Only objects implementing `AutoCloseable` are valid. Compile error otherwise.
4. **Connection inside try-with-resources in connection-pooled apps:** Closing a pooled `Connection` returns it to the pool — usually correct. But closing `Statement` or `ResultSet` inside a `try-with-resources` while the connection is shared requires careful ordering.

---

## 5.6 Multi-Catch (Java 7)

### 📖 Definition

**Multi-catch** (Java 7+) allows a single `catch` block to handle multiple exception types using the `|` operator. This eliminates duplicated exception handling code.

---

### 🔍 Deep Technical Explanation

```java
import java.io.*;
import java.sql.*;
import java.lang.reflect.*;

public class MultiCatchDemo {

    // ── BEFORE Java 7 — duplicated handling ──────────────────────────
    static void beforeMultiCatch(String input) {
        try {
            processInput(input);
        } catch (IOException e) {
            log(e);        // same handling
            recover(e);    // same handling
        } catch (SQLException e) {
            log(e);        // duplicated
            recover(e);    // duplicated
        } catch (ClassNotFoundException e) {
            log(e);        // duplicated
            recover(e);    // duplicated
        }
    }

    // ── AFTER Java 7 — clean multi-catch ─────────────────────────────
    static void afterMultiCatch(String input) {
        try {
            processInput(input);
        } catch (IOException | SQLException | ClassNotFoundException e) {
            // 'e' is effectively final — cannot reassign inside the block
            // 'e' has type: closest common supertype of caught types (Exception here)
            log(e);
            recover(e);
        }
    }

    // ── MULTI-CATCH RULES ─────────────────────────────────────────────
    static void multiCatchRules() throws Exception {
        try {
            throw new IOException("test");
        }
        // Rule 1: Types must be unrelated (no supertype/subtype relationship)
        // catch (IOException | FileNotFoundException e) // COMPILE ERROR: FileNotFoundException IS-A IOException

        // Rule 2: 'e' is implicitly final — cannot reassign
        catch (IOException | SQLException e) {
            // e = new IOException(); // COMPILE ERROR: multi-catch param is effectively final
            System.out.println(e.getMessage());
        }
    }

    // ── COMBINING WITH try-with-resources ────────────────────────────
    static String readAndParse(String path, int userId) {
        try (BufferedReader br = new BufferedReader(new FileReader(path))) {
            String line = br.readLine();
            return "User " + userId + ": " + line;
        } catch (FileNotFoundException e) {
            return "File not found: " + path; // specific — handle differently
        } catch (IOException | NumberFormatException e) {
            // multi-catch for two different exception types with same handling
            System.err.println("Error processing: " + e.getMessage());
            return null;
        }
    }

    static void processInput(String input) throws IOException, SQLException, ClassNotFoundException {
        if (input == null) throw new IOException("null input");
    }

    static void log(Exception e)    { System.err.println("[LOG] " + e); }
    static void recover(Exception e) { System.out.println("[RECOVER] Attempting recovery..."); }

    public static void main(String[] args) {
        afterMultiCatch("test");
        System.out.println(readAndParse("data.txt", 1));
    }
}
```

---

## 5.7 Enterprise Exception Design

### 📖 Definition

**Enterprise exception design** is the discipline of creating a structured, consistent, and informative exception system for production applications — covering exception hierarchies, error codes, logging strategy, exception translation layers, and global exception handling.

---

### 🔍 Deep Technical Explanation

#### Structured Exception Hierarchy for an Enterprise App

```java
// ── LAYER 1: Base application exception ───────────────────────────────
public abstract class AppException extends RuntimeException {

    private final String errorCode;          // machine-readable code: "USR_001"
    private final int    httpStatus;         // HTTP equivalent: 400, 404, 500
    private final boolean loggable;          // should this be logged?

    protected AppException(String errorCode, String message,
                           int httpStatus, boolean loggable) {
        super(message);
        this.errorCode  = errorCode;
        this.httpStatus = httpStatus;
        this.loggable   = loggable;
    }

    protected AppException(String errorCode, String message,
                           int httpStatus, boolean loggable, Throwable cause) {
        super(message, cause);
        this.errorCode  = errorCode;
        this.httpStatus = httpStatus;
        this.loggable   = loggable;
    }

    public String  getErrorCode()  { return errorCode; }
    public int     getHttpStatus() { return httpStatus; }
    public boolean isLoggable()    { return loggable; }
}

// ── LAYER 2: Domain-specific exceptions ──────────────────────────────

// 4xx — Client errors (caller's fault)
public class ValidationException extends AppException {
    private final java.util.List<String> errors;

    public ValidationException(java.util.List<String> errors) {
        super("VALIDATION_FAILED",
              "Validation failed: " + String.join(", ", errors),
              400, false); // not loggable — client error, not our bug
        this.errors = java.util.List.copyOf(errors);
    }

    public java.util.List<String> getErrors() { return errors; }
}

public class ResourceNotFoundException extends AppException {
    public ResourceNotFoundException(String resourceType, Object id) {
        super(resourceType.toUpperCase() + "_NOT_FOUND",
              resourceType + " not found: " + id,
              404, false); // expected miss — don't fill logs with it
    }
}

public class ConflictException extends AppException {
    public ConflictException(String message) {
        super("CONFLICT", message, 409, false);
    }
}

// 5xx — Server errors (our fault)
public class ExternalServiceException extends AppException {
    private final String serviceName;

    public ExternalServiceException(String serviceName, String message, Throwable cause) {
        super("EXTERNAL_SERVICE_ERROR", message, 503, true, cause); // loggable — our fault
        this.serviceName = serviceName;
    }

    public String getServiceName() { return serviceName; }
}

public class DataAccessException extends AppException {
    public DataAccessException(String operation, Throwable cause) {
        super("DB_ERROR", "Database error during: " + operation, 500, true, cause);
    }
}

// ── ERROR RESPONSE DTO — serializable to JSON ─────────────────────────
public record ErrorResponse(
    String errorCode,
    String message,
    int    httpStatus,
    java.time.Instant timestamp,
    java.util.List<String> details
) {
    public static ErrorResponse from(AppException e) {
        return new ErrorResponse(
            e.getErrorCode(),
            e.getMessage(),
            e.getHttpStatus(),
            java.time.Instant.now(),
            java.util.List.of()
        );
    }

    public static ErrorResponse from(ValidationException e) {
        return new ErrorResponse(
            e.getErrorCode(),
            e.getMessage(),
            e.getHttpStatus(),
            java.time.Instant.now(),
            e.getErrors() // include field-level error details
        );
    }
}

// ── GLOBAL EXCEPTION HANDLER (Spring-style — pattern only) ───────────
// In a real Spring Boot app this would be @RestControllerAdvice
public class GlobalExceptionHandler {

    // Logger placeholder
    static final System.Logger LOG = System.getLogger(GlobalExceptionHandler.class.getName());

    public ErrorResponse handle(Exception ex) {
        if (ex instanceof ValidationException ve) {
            // Expected — no log; just return 400
            return ErrorResponse.from(ve);
        }

        if (ex instanceof ResourceNotFoundException rne) {
            // Expected miss — no log; return 404
            return ErrorResponse.from(rne);
        }

        if (ex instanceof AppException ae) {
            if (ae.isLoggable()) {
                LOG.log(System.Logger.Level.ERROR, "Application error: " + ae.getErrorCode(), ae);
            }
            return ErrorResponse.from(ae);
        }

        // Unexpected exception — log everything including stack trace
        LOG.log(System.Logger.Level.ERROR, "Unexpected error", ex);
        AppException internal = new AppException(
            "INTERNAL_ERROR", "An unexpected error occurred", 500, true) {};
        return ErrorResponse.from(internal);
    }
}

// ── EXCEPTION TRANSLATION (Repository Layer Pattern) ──────────────────
public class UserRepositoryImpl {

    public String findById(int id) {
        try {
            // JDBC call simulation
            if (id <= 0) throw new java.sql.SQLException("Invalid ID: " + id);
            if (id == 99) return null;
            return "User#" + id;
        } catch (java.sql.SQLException e) {
            // Translate low-level JDBC exception to domain exception
            // Callers don't need to know about JDBC
            throw new DataAccessException("findById id=" + id, e);
        }
    }

    public String getOrThrow(int id) {
        String user = findById(id);
        if (user == null) throw new ResourceNotFoundException("User", id);
        return user;
    }
}

// ── DEMO ──────────────────────────────────────────────────────────────
public class EnterpriseExceptionDemo {

    public static void main(String[] args) {
        GlobalExceptionHandler handler = new GlobalExceptionHandler();
        UserRepositoryImpl repo = new UserRepositoryImpl();

        // Scenario 1: Resource not found
        try {
            repo.getOrThrow(99);
        } catch (Exception e) {
            ErrorResponse resp = handler.handle(e);
            System.out.printf("Error: %s | Status: %d | Message: %s%n",
                resp.errorCode(), resp.httpStatus(), resp.message());
        }

        // Scenario 2: DB error
        try {
            repo.findById(-1);
        } catch (Exception e) {
            ErrorResponse resp = handler.handle(e);
            System.out.printf("Error: %s | Status: %d%n",
                resp.errorCode(), resp.httpStatus());
        }

        // Scenario 3: Validation
        java.util.List<String> validationErrors = java.util.Arrays.asList(
            "name: must not be blank",
            "email: invalid format",
            "age: must be >= 18"
        );
        ErrorResponse resp = handler.handle(new ValidationException(validationErrors));
        System.out.println("Validation details: " + resp.details());
    }
}
```

---

### ⚠️ Common Mistakes

1. **`catch (Exception e) { }` — swallowing exceptions silently:** The worst mistake. At minimum, log the exception. An empty catch block hides bugs that may surface hours or days later in unrelated areas.
2. **`e.printStackTrace()` in production:** Prints to `stderr` — goes to logs but bypasses your logging framework (MDC, correlation IDs, structured JSON). Always use a proper logger: `log.error("context", e)`.
3. **Overly broad exception types in catch:** `catch (Exception e)` catches `RuntimeException`, `Error`, everything. Be specific enough to catch what you can handle.
4. **`throws Exception` on every method:** Defeats the purpose of checked exceptions — callers must now catch `Exception` which is too broad. Be specific.
5. **Logging then re-throwing:** `catch (Exception e) { log.error(e); throw e; }` logs the same exception multiple times as it propagates up. Log once, at the boundary where handling occurs.

---

### 🔄 Java Version Evolution

| Version | Change |
|---------|--------|
| Java 7 | Try-with-resources, multi-catch (`|`), suppressed exceptions (`addSuppressed`) |
| Java 9 | Effectively-final variables in try-with-resources |
| Java 10 | No exception handling changes |
| Java 14 | Helpful NullPointerException messages (JVM shows which variable was null) |
| Java 21 | No changes; exception handling stable |

---

### 🎯 Best Practices (Enterprise Level)

1. **Design a domain exception hierarchy** — one base exception per module/service, with specific subtypes.
2. **Include error codes** in exceptions — machine-readable strings like `"USER_NOT_FOUND"` for APIs, monitoring, and alerting.
3. **Translate at layer boundaries** — Repository catches `SQLException` and throws `DataAccessException`. Service never leaks `SQLException` to callers.
4. **Log once, at the top** — global exception handlers log; lower layers just throw with context.
5. **Never suppress exceptions silently** — `catch (Exception e) {}` is a code smell detectable by SonarQube, SpotBugs.
6. **Use `try-with-resources` for all `Closeable` resources** — connection, stream, file, lock.
7. **Chain exceptions always** — `throw new ServiceException("msg", cause)` — never lose the original cause.

---

### ❓ Interview Q&A

**Q1: What is the difference between `finally` and try-with-resources?**
> `finally` always runs but requires manual null checks and close calls, and if both `try` and `finally` throw, the `finally` exception overwrites the primary. Try-with-resources automatically calls `close()` on `AutoCloseable` resources, in reverse declaration order, and if both the body and `close()` throw, the original is preserved and the `close()` exception is attached as a suppressed exception — no information is lost.

**Q2: Can you `return` from inside a `finally` block? What happens?**
> Yes, but it is a dangerous anti-pattern. A `return` in `finally` overwrites any `return` in the `try` block and, critically, swallows any exception being propagated from the `try` block. The exception is silently discarded. IDEs and static analysis tools warn about this. Never use `return` in `finally`.

**Q3: What is a suppressed exception?**
> When a primary exception is being propagated and a secondary exception occurs during `close()` (in try-with-resources), the secondary is attached to the primary via `addSuppressed(Throwable)` rather than replacing it. Both exceptions are accessible: `e.getMessage()` gives the primary; `e.getSuppressed()` gives the secondary. This preserves complete diagnostic information.

**Q4: Should you catch `Error` in Java?**
> Generally no. `Error` represents JVM-level failures (`OutOfMemoryError`, `StackOverflowError`) from which the JVM cannot reliably recover. Catching and trying to continue risks corrupted state. The only common exception to the rule: catch `Error` at the very top level (e.g., in a thread's `UncaughtExceptionHandler` or framework main loop) to log it before allowing the JVM to terminate gracefully.

---

*End of PART 5 – EXCEPTION HANDLING*

*Proceeding to PART 6 – COLLECTIONS FRAMEWORK.*

---

## PART 6 – COLLECTIONS FRAMEWORK & GENERICS IN DEPTH

> **Covers:** Java 7 → Java 21 | All Collection interfaces, implementations, internals, Comparable vs Comparator, Iterator pattern, Streams, Optional, utility factory methods

---

### 6.1 The Collection Hierarchy – Every Interface Explained

#### 📖 Definition

The Java Collections Framework (JCF) is a unified architecture for representing and manipulating groups of objects. Every collection type implements or extends one of these root interfaces:

```
java.lang.Iterable<E>
  └── java.util.Collection<E>
        ├── java.util.List<E>
        ├── java.util.Set<E>
        │     └── java.util.SortedSet<E>
        │           └── java.util.NavigableSet<E>
        └── java.util.Queue<E>
              ├── java.util.Deque<E>
              └── java.util.BlockingQueue<E>  (java.util.concurrent)

java.util.Map<K,V>  (NOT a Collection)
  ├── java.util.SortedMap<K,V>
  │     └── java.util.NavigableMap<K,V>
  └── java.util.concurrent.ConcurrentMap<K,V>
```

**`Map` is NOT a `Collection`** — it maps keys to values rather than storing elements individually.

#### 🔍 Why This Hierarchy Exists

- **Program to interfaces, not implementations** — switch `ArrayList` → `LinkedList` by changing one word
- **Polymorphism** — a method accepting `Collection<String>` works for any List, Set, or Queue
- **Algorithm reuse** — `Collections.sort()`, `Collections.shuffle()` work on any `List`

#### 🏭 JVM Deep Dive — How Iterable Works

Every `for-each` loop is syntactic sugar for an `Iterator`:

```java
// Source code:
for (String s : list) { System.out.println(s); }

// Bytecode equivalent:
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
    System.out.println(s);
}
```

The compiler calls `iterator()` once, then `hasNext()` + `next()` per element. This is the **Iterator design pattern** baked into the language.

---

### 6.2 List Implementations — ArrayList vs LinkedList vs Vector

#### 📖 ArrayList — Dynamic Array

```
Internal State:
  Object[] elementData;   // backing array
  int      size;          // logical size (not capacity)

Initial capacity: 10 (Java 8+)
Growth factor:    newCapacity = oldCapacity + (oldCapacity >> 1)  → 1.5×
```

| Operation | Complexity | Why |
|-----------|-----------|-----|
| `get(i)` | O(1) | direct array index |
| `add(e)` at end | amortized O(1) | occasional resize is O(n) but rare |
| `add(i, e)` at index | O(n) | must shift right |
| `remove(i)` | O(n) | must shift left |
| `contains(e)` | O(n) | linear scan |

#### 📖 LinkedList — Doubly-Linked List

```
Node structure (private inner class):
  E    item;
  Node next;
  Node prev;

Head and tail pointers kept for O(1) add/remove at ends.
```

| Operation | Complexity | Why |
|-----------|-----------|-----|
| `get(i)` | O(n) | must traverse from head or tail |
| `addFirst(e)` / `addLast(e)` | O(1) | update head/tail pointer |
| `removeFirst()` | O(1) | update head |
| `add(i, e)` | O(n) traverse + O(1) link | find node then relink |

**LinkedList also implements `Deque`** — it is both a List and a double-ended queue.

#### ❌ Bad Code — Wrong Collection Choice

```java
// Anti-pattern: Using LinkedList for random access
List<Integer> data = new LinkedList<>();
for (int i = 0; i < 100_000; i++) data.add(i);

// O(n) per get → total O(n²)
for (int i = 0; i < data.size(); i++) {
    process(data.get(i));   // traverses from head each time
}
```

#### ✅ Good Code — Right Tool for the Job

```java
// Random access workload → ArrayList
List<Integer> data = new ArrayList<>(100_000);  // pre-size to avoid resize
for (int i = 0; i < 100_000; i++) data.add(i);
for (int i = 0; i < data.size(); i++) process(data.get(i));  // O(1) each

// Frequent front insertions → LinkedList as Deque
Deque<Task> taskQueue = new LinkedList<>();
taskQueue.addFirst(urgentTask);   // O(1)
taskQueue.addLast(normalTask);    // O(1)
Task next = taskQueue.pollFirst();// O(1)
```

#### 🧪 Full Runnable Code — List Benchmark

```java
import java.util.*;

public class ListBenchmark {

    static final int N = 100_000;

    public static void main(String[] args) {
        benchmarkRandomAccess();
        benchmarkFrontInsert();
        benchmarkIteration();
    }

    static void benchmarkRandomAccess() {
        List<Integer> al = new ArrayList<>(N);
        List<Integer> ll = new LinkedList<>();
        for (int i = 0; i < N; i++) { al.add(i); ll.add(i); }

        long t = System.nanoTime();
        for (int i = 0; i < N; i++) al.get(i);
        System.out.printf("ArrayList  random access: %,d ns%n", System.nanoTime() - t);

        t = System.nanoTime();
        for (int i = 0; i < N; i++) ll.get(i);   // O(n²) — will be MUCH slower
        System.out.printf("LinkedList random access: %,d ns%n", System.nanoTime() - t);
    }

    static void benchmarkFrontInsert() {
        List<Integer> al = new ArrayList<>();
        Deque<Integer> ll = new LinkedList<>();

        long t = System.nanoTime();
        for (int i = 0; i < N; i++) al.add(0, i);   // O(n) each → O(n²)
        System.out.printf("ArrayList  front insert:  %,d ns%n", System.nanoTime() - t);

        t = System.nanoTime();
        for (int i = 0; i < N; i++) ll.addFirst(i); // O(1) each → O(n)
        System.out.printf("LinkedList front insert:  %,d ns%n", System.nanoTime() - t);
    }

    static void benchmarkIteration() {
        List<Integer> al = new ArrayList<>(N);
        List<Integer> ll = new LinkedList<>();
        for (int i = 0; i < N; i++) { al.add(i); ll.add(i); }

        // Both are O(n) — LinkedList uses node traversal, ArrayList uses array scan
        long sum = 0;
        long t = System.nanoTime();
        for (int x : al) sum += x;
        System.out.printf("ArrayList  iteration:     %,d ns%n", System.nanoTime() - t);

        sum = 0;
        t = System.nanoTime();
        for (int x : ll) sum += x;
        System.out.printf("LinkedList iteration:     %,d ns%n", System.nanoTime() - t);
    }
}
```

---

### 6.3 Set Implementations — HashSet, LinkedHashSet, TreeSet

#### 📖 HashSet — Hash Table Backed

```
Internal state: HashMap<E, PRESENT>  where PRESENT = new Object()

HashSet IS-A HashMap with dummy values.
Every element E becomes a key in the internal map.
```

**How `add(e)` works:**
1. Compute `e.hashCode()`
2. Apply secondary hash: `(h = key.hashCode()) ^ (h >>> 16)` (Java 8+)
3. Find bucket: `index = hash & (capacity - 1)` (capacity always a power of 2)
4. If bucket empty → insert node
5. If collision → traverse linked list (Java 7) or balanced tree (Java 8+, when ≥8 entries)
6. Duplicate check via `equals()`

| Operation | Average | Worst |
|-----------|---------|-------|
| `add(e)` | O(1) | O(log n) (tree bucket) |
| `contains(e)` | O(1) | O(log n) |
| `remove(e)` | O(1) | O(log n) |
| Iteration | O(n + capacity) | — |

#### 📖 LinkedHashSet — Insertion-Order Preserved

Extends `HashSet`, backed by `LinkedHashMap`. Maintains a doubly-linked list through all entries to preserve insertion order. Iteration is O(n) (not O(n + capacity) like HashSet).

#### 📖 TreeSet — Red-Black Tree

Backed by `TreeMap`. Elements stored in sorted order (natural ordering via `Comparable`, or custom `Comparator`).

| Operation | Complexity |
|-----------|-----------|
| `add(e)` | O(log n) |
| `contains(e)` | O(log n) |
| `first()` / `last()` | O(log n) |
| `headSet(e)` / `tailSet(e)` | O(log n) |
| Iteration in order | O(n) |

#### 🔥 Critical Rule — hashCode + equals Contract

> If two objects are `equal()`, they MUST have the same `hashCode()`.  
> Objects with the same `hashCode()` need NOT be equal (collision is okay).

Violating this breaks all hash-based collections silently.

```java
// BROKEN: equals without hashCode
class Point {
    int x, y;
    @Override public boolean equals(Object o) {
        if (!(o instanceof Point p)) return false;
        return x == p.x && y == p.y;
    }
    // Missing hashCode → different instances go to different buckets
    // set.contains(new Point(1,2)) returns FALSE even after set.add(new Point(1,2))
}

// CORRECT
class Point {
    int x, y;
    @Override public boolean equals(Object o) {
        if (!(o instanceof Point p)) return false;
        return x == p.x && y == p.y;
    }
    @Override public int hashCode() {
        return Objects.hash(x, y);  // Java 7+
    }
}
```

#### 🧪 Full Runnable Code — Set Behavior Demo

```java
import java.util.*;

public class SetDemo {

    record Point(int x, int y) {}  // Records auto-generate correct equals+hashCode

    public static void main(String[] args) {
        // 1. HashSet — no guaranteed order
        Set<String> hashSet = new HashSet<>(Arrays.asList("banana", "apple", "cherry", "apple"));
        System.out.println("HashSet:       " + hashSet);  // apple appears once; order varies

        // 2. LinkedHashSet — insertion order preserved
        Set<String> linkedSet = new LinkedHashSet<>(Arrays.asList("banana", "apple", "cherry", "apple"));
        System.out.println("LinkedHashSet: " + linkedSet);  // [banana, apple, cherry]

        // 3. TreeSet — sorted order
        Set<String> treeSet = new TreeSet<>(Arrays.asList("banana", "apple", "cherry", "apple"));
        System.out.println("TreeSet:       " + treeSet);   // [apple, banana, cherry]

        // 4. TreeSet with custom Comparator (reverse order)
        Set<String> reverseSet = new TreeSet<>(Comparator.reverseOrder());
        reverseSet.addAll(Arrays.asList("banana", "apple", "cherry"));
        System.out.println("Reverse TreeSet: " + reverseSet);  // [cherry, banana, apple]

        // 5. Set operations
        Set<Integer> a = new HashSet<>(Arrays.asList(1, 2, 3, 4));
        Set<Integer> b = new HashSet<>(Arrays.asList(3, 4, 5, 6));

        Set<Integer> union = new HashSet<>(a);
        union.addAll(b);
        System.out.println("Union:        " + union);      // [1,2,3,4,5,6]

        Set<Integer> intersection = new HashSet<>(a);
        intersection.retainAll(b);
        System.out.println("Intersection: " + intersection);  // [3,4]

        Set<Integer> difference = new HashSet<>(a);
        difference.removeAll(b);
        System.out.println("Difference:   " + difference);  // [1,2]

        // 6. NavigableSet operations on TreeSet
        NavigableSet<Integer> ns = new TreeSet<>(Arrays.asList(1,3,5,7,9));
        System.out.println("floor(6):    " + ns.floor(6));    // 5 (largest ≤ 6)
        System.out.println("ceiling(6):  " + ns.ceiling(6));  // 7 (smallest ≥ 6)
        System.out.println("lower(5):    " + ns.lower(5));    // 3 (strictly less than 5)
        System.out.println("higher(5):   " + ns.higher(5));   // 7 (strictly greater than 5)
        System.out.println("subSet(3,7): " + ns.subSet(3, true, 7, false)); // [3,5]
    }
}
```

---

### 6.4 Map Implementations — HashMap, LinkedHashMap, TreeMap, EnumMap

#### 📖 HashMap Internals (Java 8+)

```
Structure: Node<K,V>[] table   (array of buckets)

Node<K,V>:
  int    hash      // cached hash of key
  K      key
  V      value
  Node   next      // linked list pointer

When bucket size ≥ 8 AND table size ≥ 64:
  → Bucket is treeified into a TreeNode<K,V> (Red-Black Tree)
When tree shrinks to ≤ 6:
  → Tree reverted to linked list (untreeify)

Load factor: 0.75 (default) — resize when size > capacity * loadFactor
Resize: doubles capacity, rehashes all entries
```

**`put(k, v)` flow:**
```
1. if table == null → initialize (capacity=16)
2. hash = (k==null) ? 0 : h ^ (h>>>16)
3. i = hash & (n-1)          // bucket index
4. if table[i] == null → new Node, done
5. else traverse list/tree:
   - if key matches (hash && equals) → replace value
   - else append/insert new Node
6. if ++size > threshold → resize()
```

**`null` keys:** HashMap allows one `null` key (always bucket 0). `Hashtable` and `ConcurrentHashMap` do NOT allow `null` keys.

#### 📖 EnumMap — Most Efficient Map for Enum Keys

```java
// Backed by a plain array indexed by Enum.ordinal()
// O(1) for all operations, no hashing needed
EnumMap<DayOfWeek, String> schedule = new EnumMap<>(DayOfWeek.class);
schedule.put(DayOfWeek.MONDAY, "Sprint planning");
schedule.put(DayOfWeek.FRIDAY, "Retrospective");
```

Use `EnumMap` whenever keys are an enum — it is faster and uses less memory than `HashMap`.

#### ❌ Bad Code — Mutable Keys in HashMap

```java
// DANGER: Using a mutable object as map key
List<String> key = new ArrayList<>(Arrays.asList("a", "b"));
Map<List<String>, Integer> map = new HashMap<>();
map.put(key, 42);

key.add("c");   // hashCode changes!
System.out.println(map.get(key));  // null — key is now in wrong bucket
System.out.println(map.size());    // 1 — entry is "lost"
```

#### ✅ Good Code — Immutable Keys

```java
// Use immutable types as keys: String, Integer, record, etc.
record PersonId(String firstName, String lastName) {}  // records are immutable

Map<PersonId, Account> accounts = new HashMap<>();
accounts.put(new PersonId("Alice", "Smith"), aliceAccount);
accounts.get(new PersonId("Alice", "Smith"));  // works correctly
```

#### 🧪 Full Runnable Code — Map Operations

```java
import java.util.*;
import java.util.stream.*;

public class MapDemo {

    public static void main(String[] args) {
        computeIfAbsent();
        mergeDemo();
        groupingDemo();
        frequencyCount();
    }

    static void computeIfAbsent() {
        // Build adjacency list — classic graph structure
        Map<String, List<String>> graph = new HashMap<>();

        // Old Java 7 way (verbose):
        // if (!graph.containsKey("A")) graph.put("A", new ArrayList<>());
        // graph.get("A").add("B");

        // Java 8+ clean way:
        graph.computeIfAbsent("A", k -> new ArrayList<>()).add("B");
        graph.computeIfAbsent("A", k -> new ArrayList<>()).add("C");
        graph.computeIfAbsent("B", k -> new ArrayList<>()).add("D");
        System.out.println("Graph: " + graph);  // {A=[B,C], B=[D]}
    }

    static void mergeDemo() {
        // Word frequency count using merge()
        String[] words = {"apple", "banana", "apple", "cherry", "banana", "apple"};
        Map<String, Integer> freq = new HashMap<>();

        for (String w : words) {
            freq.merge(w, 1, Integer::sum);
            // merge(key, value, remappingFn):
            //   if key absent → put(key, value)
            //   if key present → put(key, remappingFn(oldValue, value))
        }
        System.out.println("Frequencies: " + freq);  // {apple=3, banana=2, cherry=1}
    }

    static void groupingDemo() {
        record Employee(String name, String dept, int salary) {}

        List<Employee> employees = List.of(
            new Employee("Alice",   "Eng",  90_000),
            new Employee("Bob",     "Eng",  85_000),
            new Employee("Charlie", "HR",   70_000),
            new Employee("Diana",   "HR",   72_000),
            new Employee("Eve",     "Eng",  95_000)
        );

        // Group by department
        Map<String, List<Employee>> byDept =
            employees.stream().collect(Collectors.groupingBy(Employee::dept));
        byDept.forEach((dept, emps) ->
            System.out.printf("%-4s → %s%n", dept,
                emps.stream().map(Employee::name).toList()));

        // Average salary per department
        Map<String, Double> avgSalary = employees.stream()
            .collect(Collectors.groupingBy(Employee::dept,
                     Collectors.averagingInt(Employee::salary)));
        System.out.println("Avg salaries: " + avgSalary);

        // Count per department
        Map<String, Long> countByDept = employees.stream()
            .collect(Collectors.groupingBy(Employee::dept, Collectors.counting()));
        System.out.println("Count by dept: " + countByDept);
    }

    static void frequencyCount() {
        // getOrDefault and putIfAbsent
        Map<String, Integer> scores = new HashMap<>();
        scores.put("Alice", 90);
        scores.put("Bob",   80);

        System.out.println(scores.getOrDefault("Charlie", 0));  // 0, Charlie absent
        scores.putIfAbsent("Alice", 100);  // no-op, Alice exists
        scores.putIfAbsent("Charlie", 75); // inserts Charlie=75
        System.out.println(scores);

        // computeIfPresent — only updates if key exists
        scores.computeIfPresent("Alice", (k, v) -> v + 5);  // Alice: 90→95
        scores.computeIfPresent("Dave",  (k, v) -> v + 5);  // no-op
        System.out.println("After compute: " + scores);
    }
}
```

---

### 6.5 Queue and Deque — PriorityQueue, ArrayDeque

#### 📖 Queue Interface

`Queue` extends `Collection` with two families of operations:

| Operation | Throws exception | Returns special value |
|-----------|-----------------|----------------------|
| Insert | `add(e)` | `offer(e)` → false |
| Remove | `remove()` | `poll()` → null |
| Examine | `element()` | `peek()` → null |

**Always prefer `offer/poll/peek`** — they return null/false instead of throwing on empty/full queues.

#### 📖 PriorityQueue — Min-Heap

```
Internal structure: Object[] queue (binary heap)
Default ordering:  natural order (Comparable) = MIN at head
Custom ordering:   pass Comparator to constructor
Heap property:     parent ≤ children (min-heap)

siftUp()   called on offer() — bubbles new element up
siftDown() called on poll()  — sinks replacement element down

offer(): O(log n)
poll():  O(log n)   → always removes MINIMUM
peek():  O(1)       → returns MINIMUM without removing
```

#### 📖 ArrayDeque — Fastest General-Purpose Queue/Stack

```
Internal: Object[] elements, int head, int tail
Circular buffer — no node allocations (unlike LinkedList)

Use as Stack (LIFO): push()/pop()/peek()
Use as Queue (FIFO): offer()/poll()/peek()
Use as Deque:        addFirst()/addLast()/pollFirst()/pollLast()
```

**`ArrayDeque` vs `Stack`:** Never use `java.util.Stack` — it extends `Vector` (synchronized, slow). Use `ArrayDeque` instead.

#### 🧪 Full Runnable Code — Priority Queue Patterns

```java
import java.util.*;

public class QueueDemo {

    record Task(String name, int priority) {}

    public static void main(String[] args) {
        minHeap();
        maxHeap();
        stackVsQueue();
        dijkstraSimulation();
    }

    static void minHeap() {
        // Default: lowest number = highest priority (min-heap)
        PriorityQueue<Integer> pq = new PriorityQueue<>();
        pq.offer(5); pq.offer(1); pq.offer(3); pq.offer(2); pq.offer(4);
        System.out.print("Min-heap drain: ");
        while (!pq.isEmpty()) System.out.print(pq.poll() + " ");  // 1 2 3 4 5
        System.out.println();
    }

    static void maxHeap() {
        // Reverse order → max-heap
        PriorityQueue<Integer> maxPQ = new PriorityQueue<>(Comparator.reverseOrder());
        maxPQ.offer(5); maxPQ.offer(1); maxPQ.offer(3);
        System.out.println("Max-heap peek: " + maxPQ.peek());  // 5

        // Custom object priority
        PriorityQueue<Task> taskQueue = new PriorityQueue<>(
            Comparator.comparingInt(Task::priority));  // lowest priority number first
        taskQueue.offer(new Task("Deploy",  3));
        taskQueue.offer(new Task("Hotfix",  1));
        taskQueue.offer(new Task("Meeting", 2));

        System.out.print("Task order: ");
        while (!taskQueue.isEmpty()) System.out.print(taskQueue.poll().name() + " ");
        // Hotfix Meeting Deploy
        System.out.println();
    }

    static void stackVsQueue() {
        // Stack (LIFO) using ArrayDeque
        Deque<String> stack = new ArrayDeque<>();
        stack.push("first");   // addFirst
        stack.push("second");
        stack.push("third");
        System.out.println("Stack (LIFO): " + stack.pop() + ", " + stack.pop());  // third, second

        // Queue (FIFO) using ArrayDeque
        Queue<String> queue = new ArrayDeque<>();
        queue.offer("first");
        queue.offer("second");
        queue.offer("third");
        System.out.println("Queue (FIFO): " + queue.poll() + ", " + queue.poll());  // first, second
    }

    static void dijkstraSimulation() {
        // Shortest path — nodes processed in order of accumulated distance
        record State(int node, int dist) {}

        PriorityQueue<State> pq = new PriorityQueue<>(Comparator.comparingInt(State::dist));
        int[] dist = {Integer.MAX_VALUE, Integer.MAX_VALUE, Integer.MAX_VALUE, Integer.MAX_VALUE};
        dist[0] = 0;
        pq.offer(new State(0, 0));

        // Simplified graph: edges as (from, to, weight)
        int[][] edges = {{0,1,4},{0,2,1},{2,1,2},{1,3,1},{2,3,5}};

        while (!pq.isEmpty()) {
            State cur = pq.poll();
            if (cur.dist() > dist[cur.node()]) continue;  // stale entry
            for (int[] e : edges) {
                if (e[0] == cur.node()) {
                    int newDist = dist[cur.node()] + e[2];
                    if (newDist < dist[e[1]]) {
                        dist[e[1]] = newDist;
                        pq.offer(new State(e[1], newDist));
                    }
                }
            }
        }
        System.out.println("Shortest distances from node 0: " + Arrays.toString(dist));
        // [0, 3, 1, 4]
    }
}
```

---

### 6.6 Comparable vs Comparator — Deep Dive

#### 📖 Comparable — Natural Ordering

`java.lang.Comparable<T>` has one method: `int compareTo(T other)`

**Contract:**
- Returns negative if `this < other`
- Returns 0 if `this == other`
- Returns positive if `this > other`
- Must be consistent with `equals()` (strongly recommended)
- Must be antisymmetric: `x.compareTo(y) < 0` → `y.compareTo(x) > 0`
- Must be transitive

```java
public class Temperature implements Comparable<Temperature> {
    private final double celsius;

    public Temperature(double celsius) { this.celsius = celsius; }

    @Override
    public int compareTo(Temperature other) {
        return Double.compare(this.celsius, other.celsius);
        // NEVER return this.celsius - other.celsius (int overflow / float precision)
    }
}
```

#### 📖 Comparator — External / Multiple Orderings

`java.util.Comparator<T>` — a SAM (functional interface since Java 8)

```java
// Java 8+ Comparator chaining
Comparator<Employee> byDeptThenSalaryDesc = Comparator
    .comparing(Employee::department)                    // primary: alphabetical dept
    .thenComparingInt(Employee::salary).reversed()     // secondary: desc salary
    .thenComparing(Employee::name);                    // tertiary: name tiebreak
```

**Key static factory methods:**
- `Comparator.comparing(keyExtractor)` — using natural order of the key
- `Comparator.comparingInt/Long/Double(keyExtractor)` — avoids boxing
- `Comparator.naturalOrder()` / `Comparator.reverseOrder()`
- `Comparator.nullsFirst(comparator)` / `Comparator.nullsLast(comparator)`

#### 🧪 Full Runnable Code — Sorting Strategies

```java
import java.util.*;
import java.util.stream.*;

public class SortingDemo {

    record Product(String name, String category, double price, int stock) {}

    public static void main(String[] args) {
        List<Product> products = new ArrayList<>(List.of(
            new Product("Widget",   "Tools",     9.99,  100),
            new Product("Gadget",   "Electronics", 49.99, 25),
            new Product("Donut",    "Food",       1.99, 500),
            new Product("Sprocket", "Tools",     14.99,  50),
            new Product("Gizmo",    "Electronics", 29.99, 75),
            new Product("Muffin",   "Food",       2.49, 300)
        ));

        // 1. Sort by price ascending (natural for Double)
        products.sort(Comparator.comparingDouble(Product::price));
        System.out.println("By price asc: " +
            products.stream().map(p -> p.name() + "=$" + p.price()).toList());

        // 2. Sort by category then price descending
        products.sort(Comparator.comparing(Product::category)
                                .thenComparingDouble(Product::price)
                                .reversed());
        System.out.println("\nBy category+price desc:");
        products.forEach(p -> System.out.printf("  %-12s %-12s $%.2f%n",
            p.category(), p.name(), p.price()));

        // 3. Null-safe comparator
        List<String> withNulls = new ArrayList<>(Arrays.asList("banana", null, "apple", null, "cherry"));
        withNulls.sort(Comparator.nullsLast(Comparator.naturalOrder()));
        System.out.println("\nNulls last: " + withNulls);  // [apple, banana, cherry, null, null]

        // 4. Multi-level sort via Stream
        List<Product> sorted = products.stream()
            .filter(p -> p.stock() > 50)
            .sorted(Comparator.comparing(Product::category)
                              .thenComparingDouble(Product::price))
            .collect(Collectors.toList());
        System.out.println("\nFiltered+sorted: " + sorted.stream().map(Product::name).toList());

        // 5. Collections.sort vs List.sort — both use TimSort internally
        List<Integer> nums = new ArrayList<>(Arrays.asList(3,1,4,1,5,9,2,6));
        Collections.sort(nums);                         // calls list.sort(null)
        nums.sort(Comparator.reverseOrder());           // preferred modern way
        System.out.println("\nReverse sorted: " + nums);
    }
}
```

---

### 6.7 Iterator Pattern and ListIterator

#### 📖 Iterator — Fail-Fast vs Fail-Safe

**Fail-Fast iterators** (ArrayList, HashMap, HashSet): Throw `ConcurrentModificationException` if the collection is structurally modified while iterating. They check `modCount`.

```java
// modCount is an int field incremented on every structural modification
// iterator saves expectedModCount = modCount at creation
// next() checks: if modCount != expectedModCount → throw CME
```

**Fail-Safe iterators** (CopyOnWriteArrayList, ConcurrentHashMap): Iterate over a snapshot or allow concurrent modification without exceptions (may not see latest changes).

#### ❌ Bad Code — Modifying While Iterating

```java
List<String> list = new ArrayList<>(Arrays.asList("a","b","c","d"));
for (String s : list) {
    if (s.equals("b")) list.remove(s);  // ConcurrentModificationException!
}
```

#### ✅ Good Code — Safe Removal Patterns

```java
List<String> list = new ArrayList<>(Arrays.asList("a","b","c","d"));

// Option 1: Iterator.remove() — the only safe way to remove during iteration
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    if (it.next().equals("b")) it.remove();  // safe
}

// Option 2: Java 8 removeIf (cleaner)
list.removeIf(s -> s.equals("c"));

// Option 3: Stream filter (creates new list)
List<String> filtered = list.stream()
    .filter(s -> !s.equals("d"))
    .collect(Collectors.toList());
```

#### 📖 ListIterator — Bidirectional + Modification

```java
List<String> list = new ArrayList<>(Arrays.asList("apple", "banana", "cherry"));
ListIterator<String> lit = list.listIterator(list.size()); // start from end

// Traverse backwards
while (lit.hasPrevious()) {
    String s = lit.previous();
    lit.set(s.toUpperCase());  // replace current element
}
System.out.println(list);  // [APPLE, BANANA, CHERRY]
```

---

### 6.8 Collections Utility Class

#### 📖 Essential Static Methods

```java
// Sorting and searching
Collections.sort(list);                           // natural order, TimSort O(n log n)
Collections.sort(list, comparator);
Collections.binarySearch(sortedList, key);        // O(log n), list must be sorted
Collections.binarySearch(sortedList, key, cmp);

// Min/Max
Collections.min(collection);
Collections.max(collection, comparator);

// Shuffling and reversing
Collections.shuffle(list);
Collections.shuffle(list, random);
Collections.reverse(list);
Collections.rotate(list, distance);               // rotates elements by distance

// Frequency and disjoint
Collections.frequency(collection, element);
Collections.disjoint(c1, c2);                     // true if no common elements

// Filling and copying
Collections.fill(list, value);
Collections.copy(dest, src);                      // dest.size() must >= src.size()
Collections.nCopies(3, "hello");                  // [hello, hello, hello] — immutable

// Unmodifiable views (fail fast on mutation)
List<String> unmod = Collections.unmodifiableList(list);
Set<String>  unmodSet = Collections.unmodifiableSet(set);
Map<K,V>     unmodMap = Collections.unmodifiableMap(map);

// Synchronized wrappers (legacy — prefer java.util.concurrent)
List<String> syncList = Collections.synchronizedList(new ArrayList<>());

// Singleton and empty collections
List<String> single = Collections.singletonList("only");
Set<String>  empty  = Collections.emptySet();
Map<K,V>     emptyM = Collections.emptyMap();
```

---

### 6.9 Java 9–21 Collection Factory Methods

#### 📖 Immutable Collection Factories (Java 9+)

```java
// List.of — immutable, no nulls, no set(), no add()
List<String> fruits = List.of("apple", "banana", "cherry");

// Set.of — immutable, no duplicates allowed (throws at runtime), no nulls
Set<Integer> primes = Set.of(2, 3, 5, 7, 11);

// Map.of — up to 10 key-value pairs
Map<String, Integer> scores = Map.of(
    "Alice", 90,
    "Bob",   85,
    "Carol", 92
);

// Map.ofEntries — more than 10 pairs
Map<String, Integer> large = Map.ofEntries(
    Map.entry("a", 1),
    Map.entry("b", 2),
    Map.entry("c", 3)
    // ... can have as many as needed
);

// Map.copyOf, List.copyOf, Set.copyOf (Java 10+) — defensive copy, immutable
List<String> copy = List.copyOf(mutableList);
```

**Differences from `Collections.unmodifiableList`:**
- `Collections.unmodifiableList` is a view — changes to the original list ARE reflected
- `List.of` / `List.copyOf` are truly independent and immutable
- `List.of` prohibits `null` elements (throws `NullPointerException`)

#### 📖 Sequenced Collections (Java 21)

New interfaces added: `SequencedCollection`, `SequencedSet`, `SequencedMap`

```java
// SequencedCollection adds: getFirst(), getLast(), addFirst(), addLast(),
//                           removeFirst(), removeLast(), reversed()

SequencedCollection<String> seq = new LinkedList<>(List.of("a","b","c"));
System.out.println(seq.getFirst());    // a
System.out.println(seq.getLast());     // c
System.out.println(seq.reversed());   // [c, b, a]

// LinkedHashMap now implements SequencedMap
SequencedMap<String, Integer> map = new LinkedHashMap<>();
map.put("one", 1); map.put("two", 2); map.put("three", 3);
System.out.println(map.firstEntry());  // one=1
System.out.println(map.lastEntry());   // three=3
System.out.println(map.reversed());   // {three=3, two=2, one=1}
```

---

### 6.10 Stream API — Full Coverage

#### 📖 What is a Stream?

A `Stream<T>` is a sequence of elements supporting sequential and parallel aggregate operations. Streams are:
- **Not a data structure** — they don't store elements
- **Lazy** — intermediate operations build a pipeline; nothing executes until a terminal operation is called
- **Consumable** — a stream can be traversed only once
- **Optionally parallel** — `stream()` vs `parallelStream()`

#### 📖 Stream Pipeline Anatomy

```
Source → [Intermediate ops...] → Terminal op

Source:        Collection.stream(), Arrays.stream(), Stream.of(), Stream.generate()
Intermediate:  filter, map, flatMap, distinct, sorted, peek, limit, skip
Terminal:      forEach, collect, reduce, count, min, max, anyMatch, allMatch, findFirst
```

**Lazy evaluation — nothing runs until terminal:**
```java
Stream.of(1,2,3,4,5)
    .filter(n -> { System.out.println("filter " + n); return n % 2 == 0; })
    .map(n -> { System.out.println("map " + n); return n * 10; })
    .findFirst();  // terminal triggers execution
// Output: filter 1, filter 2, map 2  — STOPS after first match
// (NOT: filter all, then map all)
```

#### 📖 Intermediate Operations

```java
List<String> words = List.of("hello", "world", "java", "stream", "api");

// filter — keep elements matching predicate
words.stream().filter(s -> s.length() > 4).toList();  // [hello, world, stream]

// map — transform each element
words.stream().map(String::toUpperCase).toList();  // [HELLO, WORLD, ...]

// flatMap — transform each element to a stream, then flatten
List<List<Integer>> nested = List.of(List.of(1,2), List.of(3,4), List.of(5));
nested.stream().flatMap(Collection::stream).toList();  // [1,2,3,4,5]

// distinct — remove duplicates (uses equals/hashCode)
Stream.of(1,2,2,3,3,3).distinct().toList();  // [1,2,3]

// sorted — natural order or by Comparator
words.stream().sorted(Comparator.comparingInt(String::length)).toList();

// limit / skip — slicing
words.stream().skip(1).limit(3).toList();  // [world, java, stream]

// peek — for debugging; side-effect intermediate op
words.stream()
    .filter(s -> s.length() > 4)
    .peek(s -> System.out.println("after filter: " + s))
    .map(String::toUpperCase)
    .peek(s -> System.out.println("after map: " + s))
    .toList();

// takeWhile / dropWhile (Java 9) — ordered, short-circuit
Stream.of(1,2,3,4,5,1,2)
    .takeWhile(n -> n < 4)  // [1,2,3] — stops at first failure
    .toList();

Stream.of(1,2,3,4,5)
    .dropWhile(n -> n < 3)  // [3,4,5] — drops until first failure
    .toList();
```

#### 📖 Terminal Operations

```java
// forEach / forEachOrdered
stream.forEach(System.out::println);         // any order in parallel streams
stream.forEachOrdered(System.out::println);  // encounter order preserved

// collect — most powerful terminal op
List<String> list = stream.collect(Collectors.toList());  // mutable
List<String> imm  = stream.collect(Collectors.toUnmodifiableList());
String joined = stream.collect(Collectors.joining(", ", "[", "]"));
Map<Boolean, List<String>> partitioned = stream
    .collect(Collectors.partitioningBy(s -> s.length() > 4));
Map<Integer, List<String>> grouped = stream
    .collect(Collectors.groupingBy(String::length));

// reduce — fold elements
int sum = IntStream.rangeClosed(1, 100).reduce(0, Integer::sum);  // 5050
Optional<String> longest = words.stream()
    .reduce((a, b) -> a.length() >= b.length() ? a : b);

// count / min / max
long count = stream.count();
Optional<String> min = words.stream().min(Comparator.naturalOrder());

// anyMatch / allMatch / noneMatch (short-circuit)
boolean anyLong = words.stream().anyMatch(s -> s.length() > 5);
boolean allShort = words.stream().allMatch(s -> s.length() < 10);
boolean noneLong = words.stream().noneMatch(s -> s.length() > 10);

// findFirst / findAny
Optional<String> first = words.stream().filter(s -> s.startsWith("s")).findFirst();
```

#### 📖 Collectors Deep Dive

```java
// toMap — be careful with duplicate key behavior
Map<String, Integer> wordLen = words.stream()
    .collect(Collectors.toMap(
        s -> s,              // key mapper
        String::length,      // value mapper
        (a, b) -> a          // merge function (duplicate key handler)
    ));

// Counting, summing, averaging, summarizing
Map<Integer, Long> lenCount = words.stream()
    .collect(Collectors.groupingBy(String::length, Collectors.counting()));

IntSummaryStatistics stats = words.stream()
    .collect(Collectors.summarizingInt(String::length));
System.out.printf("count=%d min=%d max=%d avg=%.1f sum=%d%n",
    stats.getCount(), stats.getMin(), stats.getMax(),
    stats.getAverage(), stats.getSum());

// Nested grouping
Map<Integer, Map<Character, List<String>>> nestedGroup = words.stream()
    .collect(Collectors.groupingBy(
        String::length,
        Collectors.groupingBy(s -> s.charAt(0))
    ));

// Collector.teeing (Java 12) — two collectors, one pass
import static java.util.stream.Collectors.teeing;
record MinMax(Optional<Integer> min, Optional<Integer> max) {}

MinMax result = IntStream.rangeClosed(1, 10).boxed()
    .collect(teeing(
        Collectors.minBy(Comparator.naturalOrder()),
        Collectors.maxBy(Comparator.naturalOrder()),
        MinMax::new
    ));
System.out.println(result);  // MinMax[min=Optional[1], max=Optional[10]]
```

#### 📖 Primitive Streams

```java
// IntStream, LongStream, DoubleStream — avoid boxing overhead
IntStream.range(0, 5).forEach(System.out::println);       // 0,1,2,3,4
IntStream.rangeClosed(1, 5).sum();                        // 15
IntStream.of(1,2,3).average();                            // OptionalDouble[2.0]
IntStream.rangeClosed(1, 100).sum();                      // 5050

// Convert to object stream
IntStream.rangeClosed(1, 5).boxed().toList();             // [1,2,3,4,5]
words.stream().mapToInt(String::length).average();        // OptionalDouble

// Generate and Iterate
Stream.iterate(0, n -> n + 2).limit(5).toList();          // [0,2,4,6,8]
Stream.iterate(1, n -> n < 1000, n -> n * 2).toList();    // Java 9: [1,2,4,8,...,512]
Stream.generate(Math::random).limit(3).toList();
```

#### 📖 Parallel Streams

```java
// parallelStream() splits work across ForkJoinPool.commonPool() (default: CPU cores)
List<Integer> bigList = IntStream.rangeClosed(1, 1_000_000).boxed().toList();

long sumSeq = bigList.stream().mapToLong(Integer::longValue).sum();
long sumPar = bigList.parallelStream().mapToLong(Integer::longValue).sum();

// When to use parallel:
// ✅ Large data (> 10,000 elements)
// ✅ CPU-bound operations (no I/O, no shared mutable state)
// ✅ Operations are associative (reduce/sum/count)
// ❌ Small data — overhead exceeds benefit
// ❌ Ordered operations (forEachOrdered kills parallelism benefit)
// ❌ Shared mutable state (race conditions)
// ❌ Short pipelines with simple operations
```

---

### 6.11 Optional — Null-Safe Programming

#### 📖 What is Optional?

`java.util.Optional<T>` (Java 8+) is a container that either holds a value or is empty. It is designed as a **return type** to signal that a method might not return a value — NOT as a field type or parameter type.

```
Optional.of(value)          — non-null value, throws NPE if null
Optional.ofNullable(value)  — value or null (becomes empty if null)
Optional.empty()            — always empty
```

#### ❌ Anti-Pattern — Using Optional Wrong

```java
// Anti-pattern 1: Optional as field
class User {
    private Optional<String> nickname;  // Don't do this — use null or "" instead
}

// Anti-pattern 2: Optional.get() without isPresent()
Optional<String> name = findName();
String upper = name.get().toUpperCase();  // throws NoSuchElementException if empty

// Anti-pattern 3: Recreating null-check with Optional
if (opt.isPresent()) {
    process(opt.get());   // Same as: if (value != null) — no benefit
}

// Anti-pattern 4: Optional as parameter
void sendEmail(Optional<String> email) { ... }  // just use @Nullable or overload
```

#### ✅ Good Code — Functional Optional Chains

```java
import java.util.*;

public class OptionalDemo {

    record User(String id, String name, String email) {}
    record Address(String city, String country) {}

    static Optional<User> findUser(String id) {
        return id.startsWith("U") ? Optional.of(new User(id, "Alice", "alice@example.com"))
                                  : Optional.empty();
    }

    static Optional<Address> findAddress(User user) {
        return "Alice".equals(user.name()) ? Optional.of(new Address("London", "UK"))
                                           : Optional.empty();
    }

    public static void main(String[] args) {
        // map — transform value if present
        Optional<String> upper = findUser("U001")
            .map(User::name)
            .map(String::toUpperCase);
        System.out.println(upper);  // Optional[ALICE]

        // flatMap — when mapper returns Optional
        Optional<String> city = findUser("U001")
            .flatMap(OptionalDemo::findAddress)
            .map(Address::city);
        System.out.println(city);  // Optional[London]

        // orElse / orElseGet / orElseThrow
        String name1 = findUser("X999").map(User::name).orElse("Unknown");
        String name2 = findUser("X999").map(User::name).orElseGet(() -> "Computed-" + System.currentTimeMillis());
        User   user3 = findUser("X999").orElseThrow(() -> new RuntimeException("User not found"));

        // filter
        Optional<User> verified = findUser("U001")
            .filter(u -> u.email().contains("@"));
        System.out.println(verified.isPresent());  // true

        // ifPresent / ifPresentOrElse (Java 9)
        findUser("U001").ifPresent(u -> System.out.println("Found: " + u.name()));
        findUser("X999").ifPresentOrElse(
            u -> System.out.println("Found: " + u.name()),
            () -> System.out.println("Not found")
        );

        // or() (Java 9) — return another Optional if empty
        Optional<User> result = findUser("X999")
            .or(() -> findUser("U001"));  // fallback to another Optional
        System.out.println(result.map(User::name));  // Optional[Alice]

        // stream() (Java 9) — convert to Stream for composability
        List<User> users = List.of("U001", "X999", "U002").stream()
            .map(OptionalDemo::findUser)
            .flatMap(Optional::stream)   // unwraps present optionals, skips empty
            .toList();
        System.out.println("Found users: " + users.size());  // 1
    }
}
```

---

### 6.12 Common Mistakes in Collections

| Mistake | Symptom | Fix |
|---------|---------|-----|
| Mutable key in HashMap | `get()` returns null after key mutation | Use immutable keys (String, Integer, records) |
| Missing `hashCode()` | `HashSet.contains()` returns false | Always override both `equals()` and `hashCode()` |
| `ArrayList` for front-insert | O(n²) performance | Use `ArrayDeque` or `LinkedList` |
| `LinkedList` for random access | O(n²) get loop | Use `ArrayList` |
| Modifying during iteration | `ConcurrentModificationException` | Use `Iterator.remove()` or `removeIf()` |
| `Stack` class | Extends `Vector`, synchronized overhead | Use `ArrayDeque` |
| `Vector`/`Hashtable` | Legacy, synchronized on every method | Use `ArrayList`/`HashMap` + explicit sync if needed |
| `List.of()` with null | `NullPointerException` | Use `Arrays.asList()` or `new ArrayList<>()` for nulls |
| `Collections.unmodifiableList` thinking it's a copy | Alias — original changes visible | Use `List.copyOf()` for true immutability |
| `parallelStream` on small data | Slower than sequential | Benchmark; parallelize only large CPU-bound work |

---

### 6.13 Java Evolution — Collections

| Java Version | Feature |
|-------------|---------|
| Java 2 (1.2) | Collections Framework introduced (List, Set, Map, Collections utility) |
| Java 5 | Generics; `for-each` loop; `java.util.concurrent` (Queue, BlockingQueue, ConcurrentHashMap) |
| Java 6 | `Deque`, `NavigableSet`, `NavigableMap`, `ArrayDeque` |
| Java 7 | Diamond operator `<>`; `try-with-resources` for iterators |
| Java 8 | `Stream API`; `Optional`; `Collection.removeIf()`; `Map.computeIfAbsent()`; `Map.merge()`; `Comparator` static factories; `forEach()`; HashMap treeification (bin → RB tree) |
| Java 9 | `List.of()`, `Set.of()`, `Map.of()`, `Map.ofEntries()` (immutable factory methods); `Stream.takeWhile()`, `Stream.dropWhile()`, `Stream.iterate(seed, pred, fn)`; `Optional.or()`, `Optional.ifPresentOrElse()`, `Optional.stream()` |
| Java 10 | `List.copyOf()`, `Set.copyOf()`, `Map.copyOf()`; `Collectors.toUnmodifiableList/Set/Map()` |
| Java 11 | `Collection.toArray(IntFunction)` |
| Java 12 | `Collectors.teeing()` |
| Java 16 | `Stream.toList()` (shortcut for `Collectors.toUnmodifiableList()`) |
| Java 21 | `SequencedCollection`, `SequencedSet`, `SequencedMap` interfaces; `getFirst()`, `getLast()`, `reversed()` on List, LinkedHashSet, LinkedHashMap |

---

### 6.14 Best Practices — Collections

1. **Always declare variables using interface types:** `List<String>`, not `ArrayList<String>` — swap implementations freely.
2. **Pre-size collections when size is known:** `new ArrayList<>(expectedSize)` avoids resizes.
3. **Use `EnumMap`/`EnumSet` for enum keys** — fastest and most memory-efficient.
4. **Prefer `ArrayDeque` over `Stack` and `LinkedList` as a queue.**
5. **Use `Map.computeIfAbsent()` instead of get-null-check-put.**
6. **Use `Map.merge()` for accumulation patterns** (frequency counting, multi-map building).
7. **Immutable collections (`List.of`) by default**; make mutable only when needed.
8. **Never use raw types** — `List` instead of `List<String>` breaks generics safety.
9. **Use `removeIf()` over manual iterator loops** — cleaner, same safety.
10. **Benchmark parallel streams** — they help only for large, CPU-bound, stateless operations.

---

### 6.15 Interview Q&A — Collections

**Q: Why does HashMap use a power-of-two capacity?**  
A: To compute `index = hash & (capacity - 1)` (bitwise AND) instead of `hash % capacity` (modulo). Bitwise AND is much faster. This requires capacity to be a power of 2 (so capacity - 1 is all 1-bits).

**Q: What happens if two different keys hash to the same bucket?**  
A: A hash collision. Java 8+ stores colliding entries as a linked list; when a bucket has ≥8 entries and total table size ≥64, the list is converted to a balanced Red-Black tree (O(log n) worst case instead of O(n)).

**Q: Why is `ArrayList` faster than `LinkedList` for iteration?**  
A: CPU cache locality. `ArrayList` stores elements in a contiguous array, which benefits from hardware prefetching. `LinkedList` nodes are scattered in heap memory — each `next` pointer dereference is a potential cache miss.

**Q: What is the difference between `fail-fast` and `fail-safe` iterators?**  
A: Fail-fast (ArrayList, HashMap) throw `ConcurrentModificationException` if the collection is modified during iteration. Fail-safe (CopyOnWriteArrayList, ConcurrentHashMap) iterate over a snapshot or allow modification without throwing, but may not reflect concurrent changes.

**Q: When should you use `TreeMap` over `HashMap`?**  
A: When you need sorted key order, range queries (`subMap`, `headMap`, `tailMap`), or `firstKey()`/`lastKey()`. `TreeMap` gives O(log n) for all operations vs O(1) average for `HashMap`, so use `HashMap` unless sorted order is needed.

**Q: What is the difference between `Collection.stream()` and `Collection.parallelStream()`?**  
A: `stream()` creates a sequential stream processed by the calling thread. `parallelStream()` splits work across the `ForkJoinPool.commonPool()` threads. Parallel is beneficial only for large (>10K) CPU-bound, stateless operations; otherwise the overhead makes it slower.

**Q: What is `PECS` in Generics?**  
A: Producer Extends, Consumer Super. If a generic type produces values (you read from it), use `<? extends T>`. If it consumes values (you write to it), use `<? super T>`. Example: `Collections.copy(List<? super T> dest, List<? extends T> src)`.

**Q: Why can't you do `new ArrayList<String>().toArray()` and get `String[]`?**  
A: Due to type erasure — generic type information is erased at runtime. `toArray()` returns `Object[]`. Use `toArray(new String[0])` or `toArray(String[]::new)` (Java 11+) to get the typed array.

**Q: What is the difference between `List.of()` and `Collections.unmodifiableList()`?**  
A: `List.of()` creates a truly immutable list (deep: no view of mutable source). `Collections.unmodifiableList()` creates an unmodifiable view — if the underlying list changes, the view reflects those changes. Also, `List.of()` rejects `null` elements; `unmodifiableList` does not.

**Q: How does `Stream.flatMap` differ from `Stream.map`?**  
A: `map` applies a function returning `T` to each element, producing `Stream<T>`. `flatMap` applies a function returning `Stream<T>` to each element and flattens the result — one level of nesting is removed. Use `flatMap` to convert `Stream<List<T>>` to `Stream<T>`.

---

## PART 7 – JAVA 8 OOP FEATURES

> **Covers:** Lambda expressions (invokedynamic internals), all functional interfaces, method references (all 4 types), Stream API functional patterns, Date/Time API, default/static interface methods in OOP context, Optional as monadic type

---

### 7.1 Lambdas — Syntax, Capture Rules, and invokedynamic

#### 📖 Definition

A **lambda expression** is an anonymous function that can be treated as an instance of a functional interface. It is the mechanism by which Java gained first-class functions in Java 8.

```
Syntax:
  (parameters) -> expression
  (parameters) -> { statements; }

Zero params:     ()      -> System.out.println("hi")
One param:       x       -> x * x          (parens optional for single untyped param)
One typed param: (int x) -> x * x          (parens required when type is explicit)
Multi param:     (a, b)  -> a + b
Multi param:     (String a, String b) -> a.concat(b)
Block body:      (x, y) -> { int z = x + y; return z; }
```

#### 🔍 Why Lambdas Changed Java OOP

Before Java 8, passing behavior required anonymous inner classes — verbose, heap-allocated objects with `this` scoping issues. Lambdas:
- Eliminate boilerplate for single-method interfaces
- Enable functional-style pipelines (Stream API)
- Are NOT objects in the traditional sense — they share instances when they capture no state

#### 🏭 JVM Deep Dive — invokedynamic and LambdaMetafactory

```
Traditional anonymous class:
  javac generates: OuterClass$1.class (separate .class file)
  JVM: allocates new object each call (even if stateless)

Lambda:
  javac emits: invokedynamic instruction (not a class file)
  First call only:
    1. JVM calls LambdaMetafactory.metafactory() (bootstrap method)
    2. LambdaMetafactory uses ASM to generate a synthetic class AT RUNTIME
    3. Returns a CallSite that caches the generated MethodHandle
  Subsequent calls:
    1. Re-use the cached CallSite — no bytecode generation, no class loading
    2. For non-capturing lambdas: JVM may return a SINGLETON — no allocation!

Result:
  Non-capturing lambda (no closed-over variables):
    → Single instance reused across all invocations (JVM optimization)
  Capturing lambda (captures local variable):
    → New instance per call (must capture the variable's value)
```

**Proof with identity hash:**
```java
Runnable r1 = () -> System.out.println("hello");  // non-capturing
Runnable r2 = () -> System.out.println("hello");
System.out.println(r1 == r2);                  // likely false (different lambdas)
System.out.println(System.identityHashCode(r1) == System.identityHashCode(
    ((Runnable)() -> System.out.println("hello")))); // JVM may cache same body
```

#### 📖 Variable Capture Rules

Lambdas can access:
- Instance fields of the enclosing class (via implicit `this`)
- Static fields
- **Effectively final** local variables (not modified after assignment, since Java 8; no `final` keyword required)

```java
// COMPILES — x is effectively final
int x = 10;
Runnable r = () -> System.out.println(x);

// FAILS — x is not effectively final
int x = 10;
x = 20;  // mutation makes x not effectively final
Runnable r = () -> System.out.println(x);  // COMPILE ERROR

// WHY this restriction exists:
// Local variables live on the stack (thread-local).
// Lambda may outlive the stack frame.
// JVM captures a COPY of the local variable's value.
// If the variable could change, the lambda would see a stale copy → subtle bugs.
// "Effectively final" guarantees the copy is always correct.
```

---

### 7.2 Functional Interfaces — The Full `java.util.function` Package

#### 📖 The Four Core Categories

| Interface | Method | In → Out | Use |
|-----------|--------|----------|-----|
| `Supplier<T>` | `T get()` | none → T | Factory, lazy evaluation |
| `Consumer<T>` | `void accept(T)` | T → none | Side effects, forEach |
| `Function<T,R>` | `R apply(T)` | T → R | Transformation |
| `Predicate<T>` | `boolean test(T)` | T → boolean | Filtering, conditions |

#### 📖 All Variants

```java
// Bi- variants (two input parameters)
BiFunction<T,U,R>     R apply(T t, U u)
BiConsumer<T,U>       void accept(T t, U u)
BiPredicate<T,U>      boolean test(T t, U u)

// UnaryOperator / BinaryOperator (same type in and out)
UnaryOperator<T>      T apply(T t)               // extends Function<T,T>
BinaryOperator<T>     T apply(T t1, T t2)        // extends BiFunction<T,T,T>

// Primitive specializations (avoid boxing/unboxing)
IntSupplier           int getAsInt()
IntConsumer           void accept(int value)
IntFunction<R>        R apply(int value)
IntPredicate          boolean test(int value)
IntUnaryOperator      int applyAsInt(int operand)
IntBinaryOperator     int applyAsInt(int left, int right)
ToIntFunction<T>      int applyAsInt(T value)
// (Same for Long and Double)
```

#### 📖 Composing Functions

```java
Function<Integer, Integer> times2  = x -> x * 2;
Function<Integer, Integer> plus10  = x -> x + 10;

// andThen: apply this, then apply after
Function<Integer, Integer> times2ThenPlus10 = times2.andThen(plus10);
System.out.println(times2ThenPlus10.apply(5));  // (5*2)+10 = 20

// compose: apply before first, then apply this
Function<Integer, Integer> plus10ThenTimes2 = times2.compose(plus10);
System.out.println(plus10ThenTimes2.apply(5));  // (5+10)*2 = 30

// Predicate composition
Predicate<Integer> isPositive = n -> n > 0;
Predicate<Integer> isEven     = n -> n % 2 == 0;

Predicate<Integer> isPositiveAndEven = isPositive.and(isEven);
Predicate<Integer> isPositiveOrEven  = isPositive.or(isEven);
Predicate<Integer> isNotPositive     = isPositive.negate();

// Consumer chaining
Consumer<String> print  = System.out::println;
Consumer<String> log    = s -> System.out.println("[LOG] " + s);
Consumer<String> printAndLog = print.andThen(log);
printAndLog.accept("hello");  // prints "hello", then "[LOG] hello"
```

#### 🧪 Full Runnable Code — Functional Interface Patterns

```java
import java.util.*;
import java.util.function.*;
import java.util.stream.*;

public class FunctionalDemo {

    public static void main(String[] args) {
        supplierDemo();
        consumerDemo();
        functionPipeline();
        predicateComposition();
        customFunctionalInterface();
    }

    static void supplierDemo() {
        // Lazy initialization — only compute when needed
        Supplier<List<String>> heavyLoad = () -> {
            System.out.println("Computing expensive list...");
            return List.of("a","b","c");
        };

        Optional<List<String>> cached = Optional.empty();
        // List only computed on first access
        List<String> result = cached.orElseGet(heavyLoad);
        System.out.println(result);
    }

    static void consumerDemo() {
        List<String> names = List.of("Alice","Bob","Charlie");

        // forEach with Consumer
        Consumer<String> greet  = name -> System.out.println("Hello, " + name + "!");
        Consumer<String> record = name -> System.out.println("[AUDIT] greeted " + name);
        names.forEach(greet.andThen(record));
    }

    static void functionPipeline() {
        // Build reusable transformation pipeline
        Function<String, String> trim      = String::trim;
        Function<String, String> upper     = String::toUpperCase;
        Function<String, String> addBorder = s -> "[ " + s + " ]";

        Function<String, String> format = trim.andThen(upper).andThen(addBorder);

        List<String> raw = List.of("  hello  ", " world ", "  java  ");
        List<String> formatted = raw.stream().map(format).toList();
        System.out.println(formatted);  // [[ HELLO ], [ WORLD ], [ JAVA ]]
    }

    static void predicateComposition() {
        Predicate<String> notEmpty   = s -> !s.isEmpty();
        Predicate<String> longEnough = s -> s.length() >= 5;
        Predicate<String> noDigits   = s -> s.chars().noneMatch(Character::isDigit);

        // All three conditions must hold
        Predicate<String> valid = notEmpty.and(longEnough).and(noDigits);

        List<String> inputs = List.of("hello", "hi", "java8", "", "world");
        List<String> valid_words = inputs.stream().filter(valid).toList();
        System.out.println("Valid: " + valid_words);  // [hello, world]
    }

    @FunctionalInterface
    interface Transformer<T, R> {
        R transform(T input);

        // Default method — still a @FunctionalInterface (only ONE abstract method)
        default <V> Transformer<T, V> andThen(Transformer<R, V> after) {
            return input -> after.transform(this.transform(input));
        }
    }

    static void customFunctionalInterface() {
        Transformer<String, Integer> length  = String::length;
        Transformer<Integer, String> asStars = n -> "*".repeat(n);

        Transformer<String, String> wordToStars = length.andThen(asStars);
        System.out.println(wordToStars.transform("hello"));  // *****
    }
}
```

---

### 7.3 Method References — All Four Types

#### 📖 The Four Types

| Type | Syntax | Lambda Equivalent |
|------|--------|------------------|
| Static method | `ClassName::staticMethod` | `args -> ClassName.staticMethod(args)` |
| Instance method (bound) | `instance::instanceMethod` | `args -> instance.instanceMethod(args)` |
| Instance method (unbound) | `ClassName::instanceMethod` | `(obj, args) -> obj.instanceMethod(args)` |
| Constructor | `ClassName::new` | `args -> new ClassName(args)` |

#### 🧪 Full Runnable Code — All Four Reference Types

```java
import java.util.*;
import java.util.function.*;
import java.util.stream.*;

public class MethodReferenceDemo {

    record Person(String name, int age) {}

    // 1. Static method reference target
    static boolean isAdult(Person p) { return p.age() >= 18; }
    static String  format(Person p)  { return p.name() + "(" + p.age() + ")"; }

    public static void main(String[] args) {
        List<Person> people = List.of(
            new Person("Alice", 30),
            new Person("Bob",   17),
            new Person("Carol", 25),
            new Person("Dave",  15)
        );

        // TYPE 1: Static method reference
        // Predicate<Person> p = person -> MethodReferenceDemo.isAdult(person);
        Predicate<Person> isAdult = MethodReferenceDemo::isAdult;
        Function<Person, String> fmtFn = MethodReferenceDemo::format;

        List<String> adults = people.stream()
            .filter(isAdult)
            .map(fmtFn)
            .toList();
        System.out.println("Adults: " + adults);  // [Alice(30), Carol(25)]

        // TYPE 2: Bound instance method reference
        // specific instance is captured at the point of reference creation
        String prefix = "Hello, ";
        // Function<String, String> f = name -> prefix.concat(name);
        Function<String, String> greet = prefix::concat;
        System.out.println(greet.apply("Alice"));  // Hello, Alice

        // TYPE 3: Unbound instance method reference
        // first argument becomes the receiver object
        // Function<Person, String> f = (person) -> person.name();
        Function<Person, String> getName = Person::name;
        // Comparator<Person> c = (p1, p2) -> p1.name().compareTo(p2.name());
        Comparator<Person> byName = Comparator.comparing(Person::name);

        List<Person> sorted = people.stream().sorted(byName).toList();
        System.out.println("Sorted: " + sorted.stream().map(Person::name).toList());

        // TYPE 4: Constructor reference
        // Function<String, StringBuilder> f = s -> new StringBuilder(s);
        Function<String, StringBuilder> sbFactory = StringBuilder::new;
        // BiFunction<String, Integer, Person> f = (name, age) -> new Person(name, age);
        BiFunction<String, Integer, Person> personFactory = Person::new;

        Person alice = personFactory.apply("Alice", 30);
        System.out.println("Created: " + alice);

        // Constructor reference for array creation
        IntFunction<int[]> arrayFactory = int[]::new;
        int[] arr = arrayFactory.apply(5);
        System.out.println("Array length: " + arr.length);  // 5

        // Common pattern: Collectors.toMap with constructor ref
        Map<String, Person> byId = people.stream()
            .collect(Collectors.toMap(Person::name, Function.identity()));
        System.out.println("Map: " + byId.get("Alice"));
    }
}
```

---

### 7.4 Default and Static Interface Methods in OOP Context

#### 📖 How Default Methods Changed Interface Design

Before Java 8, adding a method to an interface broke all implementing classes. Default methods solved the **interface evolution problem** — they provide a method body, so existing implementations inherit it automatically.

```java
// Java 7 problem: can't add sort() to List without breaking all custom List implementations
// Java 8 solution: List.sort() added as default method
default void sort(Comparator<? super E> c) {
    Object[] a = this.toArray();
    Arrays.sort(a, (Comparator) c);
    // ... copy back
}
```

#### 📖 Diamond Problem Resolution

When a class implements two interfaces with conflicting default methods:

```java
interface A {
    default String greet() { return "Hello from A"; }
}

interface B {
    default String greet() { return "Hello from B"; }
}

// Rule 1: Class wins over interface — if superclass has the method, use it
// Rule 2: More specific interface wins — if B extends A, B's default wins
// Rule 3: Explicit override required — if neither rule applies

class C implements A, B {
    @Override
    public String greet() {
        return A.super.greet() + " & " + B.super.greet();  // explicit delegation
    }
}
```

#### 📖 Static Interface Methods (Java 8)

```java
interface Validator<T> {
    boolean validate(T value);

    // Static factory method — belong to the interface type, NOT inherited
    static Validator<String> notEmpty() {
        return s -> s != null && !s.isEmpty();
    }

    static Validator<String> minLength(int min) {
        return s -> s != null && s.length() >= min;
    }

    // Default combinator
    default Validator<T> and(Validator<T> other) {
        return value -> this.validate(value) && other.validate(value);
    }
}

// Usage
Validator<String> usernameValidator =
    Validator.<String>notEmpty().and(Validator.minLength(3));
System.out.println(usernameValidator.validate("Al"));    // false (too short)
System.out.println(usernameValidator.validate("Alice")); // true
```

---

### 7.5 Date/Time API — java.time (JSR-310)

#### 📖 Why the Old API Was Broken

```
java.util.Date:
  - Mutable (not thread-safe)
  - Year is offset from 1900 (new Date(2024, 1, 1) → year = 3924!)
  - Month is 0-indexed (January = 0)
  - No timezone support in class itself

java.util.Calendar:
  - Also mutable
  - Month still 0-indexed
  - Poor API design (setField(Calendar.MONTH, 0) = January)

java.util.Date and Calendar both deprecated for most uses.
```

#### 📖 Core java.time Classes

| Class | Represents | Mutable? |
|-------|-----------|----------|
| `LocalDate` | Date without time (2024-01-15) | No |
| `LocalTime` | Time without date (14:30:00) | No |
| `LocalDateTime` | Date + time, no timezone | No |
| `ZonedDateTime` | Date + time + timezone | No |
| `Instant` | Machine timestamp (epoch millis) | No |
| `Duration` | Amount of time (seconds/nanos) | No |
| `Period` | Amount of time (years/months/days) | No |
| `ZoneId` | Timezone identifier | — |
| `DateTimeFormatter` | Parse/format patterns | No |

**All are immutable and thread-safe.**

#### 🧪 Full Runnable Code — Date/Time Operations

```java
import java.time.*;
import java.time.format.*;
import java.time.temporal.*;
import java.util.*;

public class DateTimeDemo {

    public static void main(String[] args) {
        localDateOps();
        localTimeOps();
        zonedDateTimeOps();
        instantAndDuration();
        periodComparison();
        formattingParsing();
        temporalAdjusters();
    }

    static void localDateOps() {
        LocalDate today = LocalDate.now();
        LocalDate birthday = LocalDate.of(1990, Month.JUNE, 15);
        LocalDate nextWeek = today.plusWeeks(1);
        LocalDate lastMonth = today.minusMonths(1);

        System.out.println("Today:      " + today);
        System.out.println("Birthday:   " + birthday);
        System.out.println("Day of week:" + today.getDayOfWeek());
        System.out.println("Is leap:    " + today.isLeapYear());
        System.out.println("Before:     " + birthday.isBefore(today));

        // Age calculation
        Period age = Period.between(birthday, today);
        System.out.printf("Age: %d years, %d months, %d days%n",
            age.getYears(), age.getMonths(), age.getDays());
    }

    static void localTimeOps() {
        LocalTime now   = LocalTime.now();
        LocalTime noon  = LocalTime.NOON;
        LocalTime start = LocalTime.of(9, 0);
        LocalTime end   = LocalTime.of(17, 30);

        System.out.println("Now:    " + now.truncatedTo(ChronoUnit.SECONDS));
        System.out.println("Hours until midnight: " + ChronoUnit.HOURS.between(now, LocalTime.MIDNIGHT));

        Duration workday = Duration.between(start, end);
        System.out.println("Workday: " + workday.toHours() + "h " + (workday.toMinutesPart()) + "m");
    }

    static void zonedDateTimeOps() {
        ZonedDateTime londonNow = ZonedDateTime.now(ZoneId.of("Europe/London"));
        ZonedDateTime tokyoNow  = londonNow.withZoneSameInstant(ZoneId.of("Asia/Tokyo"));
        ZonedDateTime nyNow     = londonNow.withZoneSameInstant(ZoneId.of("America/New_York"));

        System.out.println("London: " + londonNow.format(DateTimeFormatter.ofPattern("HH:mm z")));
        System.out.println("Tokyo:  " + tokyoNow.format(DateTimeFormatter.ofPattern("HH:mm z")));
        System.out.println("NY:     " + nyNow.format(DateTimeFormatter.ofPattern("HH:mm z")));

        // Convert to Instant (UTC machine time) — safe for storage/comparison
        Instant londonInstant = londonNow.toInstant();
        Instant tokyoInstant  = tokyoNow.toInstant();
        System.out.println("Same instant: " + londonInstant.equals(tokyoInstant));  // true
    }

    static void instantAndDuration() {
        Instant start = Instant.now();
        // Simulate work
        try { Thread.sleep(10); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        Instant end = Instant.now();

        Duration elapsed = Duration.between(start, end);
        System.out.printf("Elapsed: %d ms%n", elapsed.toMillis());

        // Duration arithmetic
        Duration twoHours   = Duration.ofHours(2);
        Duration thirtyMins = Duration.ofMinutes(30);
        Duration total      = twoHours.plus(thirtyMins);
        System.out.println("Total: " + total.toHours() + "h " + total.toMinutesPart() + "m");
    }

    static void periodComparison() {
        LocalDate start = LocalDate.of(2020, 1, 1);
        LocalDate end   = LocalDate.of(2024, 6, 15);

        Period p = Period.between(start, end);
        System.out.printf("Period: %d years, %d months, %d days%n",
            p.getYears(), p.getMonths(), p.getDays());

        long daysBetween = ChronoUnit.DAYS.between(start, end);
        System.out.println("Total days: " + daysBetween);
    }

    static void formattingParsing() {
        LocalDateTime now = LocalDateTime.now();

        // Standard ISO formats
        System.out.println(now.format(DateTimeFormatter.ISO_LOCAL_DATE_TIME));

        // Custom pattern
        DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd MMM yyyy HH:mm:ss", Locale.ENGLISH);
        System.out.println(now.format(fmt));

        // Parsing
        LocalDate parsed = LocalDate.parse("15 Jun 2024",
            DateTimeFormatter.ofPattern("dd MMM yyyy", Locale.ENGLISH));
        System.out.println("Parsed: " + parsed);

        // Safe parsing (try-catch or optional)
        try {
            LocalDate.parse("not-a-date", DateTimeFormatter.ISO_LOCAL_DATE);
        } catch (DateTimeParseException e) {
            System.out.println("Parse failed: " + e.getMessage());
        }
    }

    static void temporalAdjusters() {
        LocalDate today = LocalDate.now();

        // Built-in adjusters
        LocalDate firstDayOfMonth  = today.with(TemporalAdjusters.firstDayOfMonth());
        LocalDate lastDayOfMonth   = today.with(TemporalAdjusters.lastDayOfMonth());
        LocalDate nextMonday       = today.with(TemporalAdjusters.next(DayOfWeek.MONDAY));
        LocalDate firstMondayMonth = today.with(TemporalAdjusters.firstInMonth(DayOfWeek.MONDAY));

        System.out.println("First of month: " + firstDayOfMonth);
        System.out.println("Last of month:  " + lastDayOfMonth);
        System.out.println("Next Monday:    " + nextMonday);
        System.out.println("First Monday:   " + firstMondayMonth);

        // Custom adjuster — next business day
        TemporalAdjuster nextBusinessDay = date -> {
            DayOfWeek dow = DayOfWeek.from(date);
            int daysToAdd = switch (dow) {
                case FRIDAY   -> 3;
                case SATURDAY -> 2;
                default       -> 1;
            };
            return date.plus(daysToAdd, ChronoUnit.DAYS);
        };

        LocalDate nextBizDay = today.with(nextBusinessDay);
        System.out.println("Next business day: " + nextBizDay);
    }
}
```

---

### 7.6 Streams as Functional OOP — Advanced Patterns

#### 📖 Custom Collector

```java
import java.util.*;
import java.util.function.*;
import java.util.stream.*;

// Custom collector: group strings by first character into a TreeMap<Character, List<String>>
public class CustomCollectorDemo {

    static <T> Collector<String, ?, Map<Character, List<String>>> byFirstChar() {
        return Collector.of(
            TreeMap::new,                                    // supplier: create container
            (map, s) -> {                                    // accumulator
                if (!s.isEmpty())
                    map.computeIfAbsent(s.charAt(0), k -> new ArrayList<>()).add(s);
            },
            (map1, map2) -> {                                // combiner (parallel)
                map2.forEach((k, v) ->
                    map1.merge(k, v, (l1, l2) -> { l1.addAll(l2); return l1; }));
                return map1;
            }
            // No finisher needed — TreeMap IS the final result
        );
    }

    public static void main(String[] args) {
        List<String> words = List.of("apple","avocado","banana","blueberry","cherry","cranberry");
        Map<Character, List<String>> grouped = words.stream().collect(byFirstChar());
        grouped.forEach((k, v) -> System.out.println(k + " → " + v));
        // a → [apple, avocado]
        // b → [banana, blueberry]
        // c → [cherry, cranberry]
    }
}
```

#### 📖 Infinite Streams and Short-Circuiting

```java
// Infinite stream — MUST use limit() or short-circuit terminal
Stream<Integer> naturals = Stream.iterate(1, n -> n + 1);

// Find first number > 100 divisible by 7 and 11
int result = naturals
    .filter(n -> n % 7 == 0 && n % 11 == 0)
    .findFirst()
    .orElseThrow();
System.out.println(result);  // 154

// Fibonacci stream
Stream<long[]> fibStream = Stream.iterate(
    new long[]{0, 1},
    f -> new long[]{f[1], f[0] + f[1]}
);
fibStream.limit(10).map(f -> f[0]).forEach(n -> System.out.print(n + " "));
// 0 1 1 2 3 5 8 13 21 34
```

#### 📖 Stream vs For-Loop — When to Use Each

| Scenario | Stream | For-Loop |
|----------|--------|----------|
| Complex transformation pipeline | ✅ Readable | Verbose |
| Simple indexed access | Awkward | ✅ Natural |
| Early return/break | ✅ findFirst | ✅ break |
| Checked exception propagation | ❌ Awkward wrapper | ✅ Natural |
| Parallel execution | ✅ parallelStream | Complex |
| Mutation of outer state | ❌ Avoid | ✅ Natural |
| Performance-critical small loop | Overhead | ✅ Faster |

---

### 7.7 Common Mistakes — Java 8 Features

| Mistake | Symptom | Fix |
|---------|---------|-----|
| Lambda capturing non-effectively-final | Compile error | Use `final` or copy to new local var |
| `null` in `List.of()` | `NullPointerException` at runtime | Use `Arrays.asList()` if nulls needed |
| `Optional.get()` without check | `NoSuchElementException` | Use `orElse`/`orElseGet`/`orElseThrow` |
| Ignoring `Optional` — just calling `get()` | No better than null check | Use functional methods (`map`, `filter`, `ifPresent`) |
| Using `forEach` for side effects in parallel stream | Non-deterministic order | Use `forEachOrdered` or collect then process |
| Checked exceptions in lambda | Compile error | Wrap in unchecked, or use helper method |
| Date/time with old `java.util.Date` | Mutable, timezone bugs | Use `java.time.*` exclusively |
| `Date.compareTo()` for range checks | Off-by-one from epoch math | Use `LocalDate.isBefore()`, `isAfter()`, `isEqual()` |

---

### 7.8 Java Evolution — Java 8 Features

| Feature | Java Version | Impact |
|---------|-------------|--------|
| Lambda expressions | Java 8 | First-class functions, enables functional style |
| `@FunctionalInterface` | Java 8 | Compiler-enforced SAM contracts |
| `java.util.function.*` | Java 8 | 43 standard functional interfaces |
| Default interface methods | Java 8 | Interface evolution without breaking changes |
| Static interface methods | Java 8 | Factory methods on interfaces |
| Stream API | Java 8 | Declarative data processing pipelines |
| `Optional<T>` | Java 8 | Explicit nullable return type |
| `java.time.*` (JSR-310) | Java 8 | Immutable, correct Date/Time API |
| Method references | Java 8 | Syntactic sugar over lambdas |
| `Map.computeIfAbsent/merge` | Java 8 | Atomic map update operations |
| `CompletableFuture` | Java 8 | Async programming with functional composition |
| `Nashorn` JavaScript engine | Java 8 | Embedded JS (deprecated Java 11, removed Java 15) |
| `StringJoiner` | Java 8 | Precursor to `String.join()` |
| `Base64` | Java 8 | Standard encoding without 3rd-party libs |

---

### 7.9 Best Practices — Java 8 OOP

1. **Keep lambdas short** — if a lambda exceeds 3 lines, extract a named method and use a method reference.
2. **Use method references over lambdas** when they are direct: `String::trim` is clearer than `s -> s.trim()`.
3. **Prefer primitive streams** (`IntStream`, `LongStream`, `DoubleStream`) over boxed types for numeric operations.
4. **Never use `Optional` as a field, parameter, or collection element** — use it only as a method return type.
5. **Always use `java.time`** — never `java.util.Date` or `Calendar` in new code.
6. **Store `DateTimeFormatter` as a constant** — it is thread-safe and expensive to create.
7. **Use `Comparator.comparing()` chain** instead of manual `compareTo` in lambdas.
8. **Prefer `Collectors.toUnmodifiableList()`** (Java 10) or `stream().toList()` (Java 16) over `Collectors.toList()` when mutation is not needed.
9. **Do not use `parallelStream()` by default** — measure first, then parallelize only CPU-bound operations on large datasets.
10. **Compose `Predicate` and `Function`** rather than writing complex lambda bodies.

---

### 7.10 Interview Q&A — Java 8

**Q: What is effectively final and why does Java require it for lambda captures?**  
A: A variable is effectively final if it is never assigned after initialization. Java requires this because local variables live on the stack — if the lambda outlives the stack frame (e.g., stored in a field), it captures a copy of the value. If the variable could be reassigned, the lambda would hold a stale copy, leading to subtle bugs. "Effectively final" guarantees correctness without requiring the `final` keyword.

**Q: What is the difference between `map` and `flatMap` in streams?**  
A: `map` applies a `Function<T, R>` producing `Stream<R>`. `flatMap` applies a `Function<T, Stream<R>>` and flattens the resulting streams into one `Stream<R>`. Use `flatMap` when each element produces multiple output elements (e.g., splitting strings into words, or `Optional::stream` to skip empty optionals).

**Q: How does `invokedynamic` make lambdas faster than anonymous inner classes?**  
A: With anonymous inner classes, the compiler generates a `.class` file and the JVM allocates a new object every call. With `invokedynamic`, the first call triggers `LambdaMetafactory` to generate a synthetic class once and cache a `MethodHandle`. Subsequent calls re-use the cached handle. For non-capturing lambdas, the JVM can return a singleton — zero allocation per call.

**Q: What is the difference between `Comparator.comparing()` and `Comparable.compareTo()`?**  
A: `Comparable` defines the natural ordering of a class (intrinsic, one ordering per class). `Comparator` defines an external ordering that can be created ad-hoc, composed, reversed, and passed as a strategy. Use `Comparable` for the primary, obvious ordering; use `Comparator` for alternative orderings or when you cannot modify the class.

**Q: Why is `Optional` not serializable?**  
A: By design — `Optional` is intended as a short-lived return type to signal nullability, not as a persistent data structure. Serializable `Optional` would encourage storing it in fields, which is an anti-pattern. If you need a serializable nullable field, use `@Nullable` or a plain reference.

**Q: What are the advantages of `java.time` over `java.util.Date`?**  
A: `java.time` is immutable (thread-safe), has clear separation of concepts (date, time, datetime, timezone, duration, period), uses sane defaults (months are 1-indexed, year is actual year), has a fluent API (`plus()`, `minus()`, `with()`), and integrates with `DateTimeFormatter` (also thread-safe). `java.util.Date` is mutable, has confusing month/year offsets, and mixes timezone into the class design inconsistently.

---

## PART 8 – JAVA 17 MODERN OOP FEATURES

> **Covers:** Java 9–17 features relevant to OOP — Text Blocks (Java 15), Records (Java 16), Sealed Classes (Java 17), Pattern Matching instanceof (Java 16), Switch Expressions (Java 14), Local Variable Type Inference `var` (Java 10), Private Interface Methods (Java 9)

---

### 8.1 Text Blocks — Java 15 (JEP 378)

#### 📖 Definition

A **text block** is a multi-line string literal that avoids the need for most escape sequences and automatically handles indentation. It begins with `"""` followed by a newline.

```java
// Old way
String json = "{\n" +
              "  \"name\": \"Alice\",\n" +
              "  \"age\": 30\n" +
              "}";

// Text block (Java 15+)
String json = """
        {
          "name": "Alice",
          "age": 30
        }
        """;
```

#### 📖 Indentation Algorithm

The compiler finds the common leading whitespace across all non-empty lines and removes it (**re-indentation**). The position of the closing `"""` controls trailing whitespace and the final newline:

```
"""
        {                  ← 8 spaces leading whitespace
          "name": "Alice"  ← 10 spaces
        }
        """                ← closing """ at 8 spaces → removes 8 spaces from all lines

Result (after re-indentation):
{
  "name": "Alice"
}
                           ← includes final newline (closing """ on own line)
```

```java
// No trailing newline: put closing """ on last content line
String noNewline = """
        hello""";   // "hello" — no trailing \n
```

#### 📖 Text Block Methods

```java
String template = """
        SELECT *
        FROM users
        WHERE id = ?
        """;

// stripIndent()   — same re-indentation as compiler (runtime)
// translateEscapes() — process \n, \t, \\ in text blocks
// formatted(args) — String.format() equivalent for text blocks (Java 15)
String query = """
        SELECT %s
        FROM %s
        WHERE %s
        """.formatted("name", "users", "id = 1");
```

#### 🧪 Full Runnable Code — Text Block Use Cases

```java
public class TextBlockDemo {

    public static void main(String[] args) {
        // SQL
        String sql = """
                SELECT u.name, u.email, o.total
                FROM users u
                JOIN orders o ON u.id = o.user_id
                WHERE o.status = 'CONFIRMED'
                  AND o.created_at > '2024-01-01'
                ORDER BY o.total DESC
                LIMIT 10
                """;
        System.out.println("SQL:\n" + sql);

        // JSON template
        String name = "Alice";
        int age = 30;
        String json = """
                {
                  "name": "%s",
                  "age": %d,
                  "active": true
                }
                """.formatted(name, age);
        System.out.println("JSON:\n" + json);

        // HTML
        String html = """
                <!DOCTYPE html>
                <html>
                  <head><title>Report</title></head>
                  <body>
                    <h1>Hello, %s!</h1>
                    <p>Age: %d</p>
                  </body>
                </html>
                """.formatted(name, age);
        System.out.println("HTML length: " + html.length());

        // Escaping inside text blocks
        String withQuotes = """
                She said, "Hello!"
                He replied, "Hi there!"
                Tab:\there
                """;
        System.out.println(withQuotes);

        // Line continuation with \  (no newline at this point)
        String singleLine = """
                This is a very long line \
                that continues here.
                """;
        System.out.println(singleLine);
        // "This is a very long line that continues here.\n"
    }
}
```

---

### 8.2 Records — Java 16 (JEP 395)

#### 📖 Definition

A **record** is a transparent, immutable data carrier class. It automatically generates:
- `private final` fields for each component
- A canonical constructor (validates all components)
- `accessor` methods (component name, no `get` prefix)
- `equals()` based on all components
- `hashCode()` based on all components
- `toString()` showing all components

```java
// Declaration
public record Point(int x, int y) {}

// Equivalent traditional class (simplified):
public final class Point {
    private final int x;
    private final int y;
    public Point(int x, int y) { this.x = x; this.y = y; }
    public int x() { return x; }
    public int y() { return y; }
    @Override public boolean equals(Object o) { ... }
    @Override public int hashCode() { ... }
    @Override public String toString() { return "Point[x=" + x + ", y=" + y + "]"; }
}
```

#### 🏭 JVM Deep Dive — What Records Are

Records compile to `final` classes extending `java.lang.Record`. The JVM treats them as ordinary classes — no special bytecode. The compiler generates the boilerplate. Records:
- Are `final` — cannot be extended (but can implement interfaces)
- Cannot have `instance` fields beyond components (can have `static` fields)
- Component fields are `private final` — no setters
- Can have additional methods, static factories, and inner classes

#### 📖 Customizing Records

```java
public record Range(int min, int max) {

    // Compact canonical constructor — parameters are pre-assigned
    // no need to write this.min = min; compiler adds it after
    public Range {
        if (min > max)
            throw new IllegalArgumentException("min (%d) > max (%d)".formatted(min, max));
        // Optional: normalize
        min = Math.min(min, max);  // reassign parameter (NOT the field)
    }

    // Additional constructor — must delegate to canonical
    public Range(int value) {
        this(value, value);
    }

    // Additional methods
    public int length() { return max - min; }
    public boolean contains(int value) { return value >= min && value <= max; }
    public boolean overlaps(Range other) { return min < other.max && max > other.min; }

    // Static factory
    public static Range of(int min, int max) { return new Range(min, max); }

    // Override toString for custom format
    @Override
    public String toString() { return "[%d, %d]".formatted(min, max); }
}
```

#### 📖 Records Implementing Interfaces

```java
interface Shape {
    double area();
    double perimeter();
}

record Circle(double radius) implements Shape {
    public Circle {
        if (radius <= 0) throw new IllegalArgumentException("Radius must be positive");
    }

    @Override public double area()      { return Math.PI * radius * radius; }
    @Override public double perimeter() { return 2 * Math.PI * radius; }
}

record Rectangle(double width, double height) implements Shape {
    public Rectangle {
        if (width <= 0 || height <= 0) throw new IllegalArgumentException("Dimensions must be positive");
    }

    @Override public double area()      { return width * height; }
    @Override public double perimeter() { return 2 * (width + height); }
}
```

#### 🧪 Full Runnable Code — Records in Enterprise Patterns

```java
import java.util.*;
import java.util.stream.*;
import java.time.*;

public class RecordDemo {

    // Domain records
    record UserId(String value) {
        public UserId {
            if (value == null || value.isBlank())
                throw new IllegalArgumentException("UserId cannot be blank");
        }
    }

    record Money(long cents, String currency) {
        public static Money of(double amount, String currency) {
            return new Money(Math.round(amount * 100), currency);
        }

        public Money add(Money other) {
            if (!currency.equals(other.currency))
                throw new IllegalArgumentException("Currency mismatch");
            return new Money(cents + other.cents, currency);
        }

        @Override public String toString() {
            return "%.2f %s".formatted(cents / 100.0, currency);
        }
    }

    record OrderItem(String productId, int quantity, Money unitPrice) {
        public Money total() { return new Money(unitPrice.cents() * quantity, unitPrice.currency()); }
    }

    record Order(String orderId, UserId userId, List<OrderItem> items, Instant createdAt) {
        public Order {
            items = List.copyOf(items);  // defensive copy in compact constructor
        }

        public Money total() {
            return items.stream()
                .map(OrderItem::total)
                .reduce(new Money(0, "USD"), Money::add);
        }

        public int itemCount() { return items.size(); }
    }

    // Generic Result record (replaces Optional for error handling)
    sealed interface Result<T> permits Result.Ok, Result.Err {
        record Ok<T>(T value)     implements Result<T> {}
        record Err<T>(String msg) implements Result<T> {}

        static <T> Result<T> ok(T value)    { return new Ok<>(value); }
        static <T> Result<T> err(String msg) { return new Err<>(msg); }

        default boolean isOk()  { return this instanceof Ok<T>; }
        default T valueOrNull() {
            return switch (this) {
                case Ok<T> ok   -> ok.value();
                case Err<T> err -> null;
            };
        }
    }

    public static void main(String[] args) {
        // Create domain objects
        var userId = new UserId("user-123");
        var items = List.of(
            new OrderItem("prod-A", 2, Money.of(29.99, "USD")),
            new OrderItem("prod-B", 1, Money.of(49.99, "USD"))
        );
        var order = new Order("order-001", userId, items, Instant.now());

        System.out.println("Order: " + order.orderId());
        System.out.println("Items: " + order.itemCount());
        System.out.println("Total: " + order.total());

        // Records work perfectly with streams
        var totals = items.stream()
            .map(i -> "%s → %s".formatted(i.productId(), i.total()))
            .toList();
        totals.forEach(System.out::println);

        // Records as map keys (correct equals/hashCode)
        Map<UserId, Order> ordersByUser = new HashMap<>();
        ordersByUser.put(userId, order);
        System.out.println("Found: " + ordersByUser.containsKey(new UserId("user-123")));  // true

        // Result monad
        Result<Integer> ok  = Result.ok(42);
        Result<Integer> err = Result.err("Not found");
        System.out.println("Ok: " + ok.isOk() + ", Err: " + err.isOk());
    }
}
```

---

### 8.3 Sealed Classes — Java 17 (JEP 409)

#### 📖 Definition

A **sealed class** (or interface) restricts which classes or interfaces may extend/implement it. The permitted subtypes must be declared with `permits` and must be in the same package (or same compilation unit in Java 17).

```java
sealed interface Shape permits Circle, Rectangle, Triangle {}

record Circle(double radius) implements Shape {}
record Rectangle(double width, double height) implements Shape {}
final class Triangle implements Shape {
    final double a, b, c;
    Triangle(double a, double b, double c) { this.a = a; this.b = b; this.c = c; }
}
```

**Permitted subtype rules:**
- Must be `final` (no further extension), `sealed` (further restricted), or `non-sealed` (open again)
- Must be in the same package or module as the sealed type
- Must directly extend/implement the sealed type

```java
// Non-sealed opens the hierarchy again
non-sealed class OpenShape implements Shape { }  // anything can extend OpenShape

// Sealed chain
sealed class Vehicle permits Car, Truck, Motorcycle {}
sealed class Car     permits Sedan, SUV, Coupe     {}
final  class Sedan   extends Car {}
```

#### 🔍 Why Sealed Classes — Exhaustive Type Checking

```java
// Without sealed: compiler can't know all subtypes of Shape
// Must add default case or risk missing subtypes

// With sealed: compiler knows EVERY permitted type
sealed interface Expr permits Num, Add, Mul {}
record Num(int value)         implements Expr {}
record Add(Expr left, Expr right) implements Expr {}
record Mul(Expr left, Expr right) implements Expr {}

// Pattern matching switch — compiler verifies exhaustiveness
int evaluate(Expr expr) {
    return switch (expr) {
        case Num n   -> n.value();
        case Add a   -> evaluate(a.left()) + evaluate(a.right());
        case Mul m   -> evaluate(m.left()) * evaluate(m.right());
        // NO default needed — compiler knows there are exactly 3 subtypes
    };
}
```

#### 🏭 JVM Deep Dive — Sealed Classes in Bytecode

Sealed information is stored in the class file as:
- `PermittedSubclasses` attribute on the sealed class — lists permitted subtypes
- `NestHost` / `NestMembers` when subtypes are inner classes

The JVM does NOT enforce sealing at runtime in Java 17 (enforcement is at compile time by javac). Reflection can inspect `Class.permittedSubclasses()`.

```java
// Reflection API for sealed classes
Class<?> shapeClass = Shape.class;
System.out.println(shapeClass.isSealed());          // true
Class<?>[] permitted = shapeClass.getPermittedSubclasses();
for (Class<?> c : permitted) System.out.println(c.getSimpleName());
```

#### 🧪 Full Runnable Code — Sealed Classes as ADTs

```java
public class SealedDemo {

    // Algebraic Data Type: HTTP Response
    sealed interface HttpResponse permits HttpResponse.Success, HttpResponse.Redirect,
                                          HttpResponse.ClientError, HttpResponse.ServerError {}

    record Success(int code, String body) implements HttpResponse {
        public Success { if (code < 200 || code > 299) throw new IllegalArgumentException(); }
    }

    record Redirect(int code, String location) implements HttpResponse {
        public Redirect { if (code < 300 || code > 399) throw new IllegalArgumentException(); }
    }

    record ClientError(int code, String message) implements HttpResponse {
        public ClientError { if (code < 400 || code > 499) throw new IllegalArgumentException(); }
    }

    record ServerError(int code, String message, Throwable cause) implements HttpResponse {
        public ServerError { if (code < 500 || code > 599) throw new IllegalArgumentException(); }
    }

    // Process — exhaustive, compiler-verified, no default needed
    static String processResponse(HttpResponse response) {
        return switch (response) {
            case Success(var code, var body)        -> "OK %d: %s".formatted(code, body.substring(0, Math.min(50, body.length())));
            case Redirect(var code, var loc)        -> "REDIRECT %d → %s".formatted(code, loc);
            case ClientError(var code, var msg)     -> "CLIENT ERROR %d: %s".formatted(code, msg);
            case ServerError(var code, var msg, var cause) ->
                "SERVER ERROR %d: %s (caused by: %s)".formatted(code, msg,
                    cause != null ? cause.getClass().getSimpleName() : "none");
        };
    }

    // Expression evaluator — sealed interface as language AST
    sealed interface JsonValue permits JsonValue.JsonNull, JsonValue.JsonBool,
                                        JsonValue.JsonNumber, JsonValue.JsonString,
                                        JsonValue.JsonArray, JsonValue.JsonObject {}

    record JsonNull()                     implements JsonValue {}
    record JsonBool(boolean value)        implements JsonValue {}
    record JsonNumber(double value)       implements JsonValue {}
    record JsonString(String value)       implements JsonValue {}
    record JsonArray(java.util.List<JsonValue> elements) implements JsonValue {}
    record JsonObject(java.util.Map<String, JsonValue> fields) implements JsonValue {}

    static String toJsonString(JsonValue val) {
        return switch (val) {
            case JsonNull()         -> "null";
            case JsonBool(var b)    -> String.valueOf(b);
            case JsonNumber(var n)  -> n == Math.floor(n) ? String.valueOf((long)n) : String.valueOf(n);
            case JsonString(var s)  -> "\"" + s.replace("\"", "\\\"") + "\"";
            case JsonArray(var els) ->
                "[" + els.stream().map(SealedDemo::toJsonString)
                         .collect(java.util.stream.Collectors.joining(",")) + "]";
            case JsonObject(var flds) ->
                "{" + flds.entrySet().stream()
                         .map(e -> "\"" + e.getKey() + "\":" + toJsonString(e.getValue()))
                         .collect(java.util.stream.Collectors.joining(",")) + "}";
        };
    }

    public static void main(String[] args) {
        // HTTP Response examples
        var responses = java.util.List.of(
            new Success(200, "Hello World"),
            new Redirect(301, "https://example.com/new"),
            new ClientError(404, "Not Found"),
            new ServerError(500, "Internal Error", new RuntimeException("DB failure"))
        );
        responses.stream().map(SealedDemo::processResponse).forEach(System.out::println);

        // JSON serialization
        var json = new JsonObject(java.util.Map.of(
            "name",   new JsonString("Alice"),
            "age",    new JsonNumber(30),
            "active", new JsonBool(true),
            "scores", new JsonArray(java.util.List.of(new JsonNumber(95), new JsonNumber(87)))
        ));
        System.out.println(toJsonString(json));
    }
}
```

---

### 8.4 Pattern Matching for instanceof — Java 16 (JEP 394)

#### 📖 Definition

Pattern matching for `instanceof` combines the type check and cast into a single expression, eliminating the redundant cast:

```java
// Old Java
Object obj = "Hello";
if (obj instanceof String) {
    String s = (String) obj;  // redundant — we already know it's a String
    System.out.println(s.toUpperCase());
}

// Java 16+ pattern matching
if (obj instanceof String s) {         // test AND bind
    System.out.println(s.toUpperCase());
}

// Negation — binding variable NOT in scope in the negated branch
if (!(obj instanceof String s)) {
    System.out.println("Not a string");
} else {
    System.out.println(s.length());  // s in scope here
}

// Guards with && (variable scoped to true branch)
if (obj instanceof String s && s.length() > 5) {
    System.out.println("Long string: " + s);
}
```

#### 📖 Pattern Variables in Switch (Java 21, preview Java 17)

```java
// Pattern matching in switch expressions (finalized Java 21, shown here for context)
static double area(Object shape) {
    return switch (shape) {
        case Circle c    -> Math.PI * c.radius() * c.radius();
        case Rectangle r -> r.width() * r.height();
        case null        -> throw new NullPointerException("shape is null");
        default          -> throw new IllegalArgumentException("Unknown shape: " + shape);
    };
}
```

#### 🧪 Full Runnable Code — Pattern Matching in OOP

```java
import java.util.*;

public class PatternMatchingDemo {

    sealed interface Animal permits Dog, Cat, Bird {}
    record Dog(String name, String breed)   implements Animal {}
    record Cat(String name, boolean indoor) implements Animal {}
    record Bird(String name, boolean canFly) implements Animal {}

    static String describe(Animal animal) {
        // Java 21 pattern matching switch — shows full power
        return switch (animal) {
            case Dog d when d.breed().equals("Labrador") ->
                d.name() + " is a friendly Labrador";
            case Dog d ->
                d.name() + " is a " + d.breed();
            case Cat c when c.indoor() ->
                c.name() + " is an indoor cat";
            case Cat c ->
                c.name() + " is an outdoor cat";
            case Bird b when b.canFly() ->
                b.name() + " can fly";
            case Bird b ->
                b.name() + " cannot fly (like a penguin)";
        };
    }

    // Visitor-like dispatch using pattern matching (no visitor boilerplate)
    sealed interface Notification permits EmailNotification, SmsNotification, PushNotification {}
    record EmailNotification(String to, String subject, String body) implements Notification {}
    record SmsNotification(String phone, String message)              implements Notification {}
    record PushNotification(String deviceId, String title, String message) implements Notification {}

    interface NotificationSender {
        void send(Notification n);
    }

    static NotificationSender loggingSender() {
        return notification -> {
            String description = switch (notification) {
                case EmailNotification e ->
                    "EMAIL to=%s subject=%s".formatted(e.to(), e.subject());
                case SmsNotification s ->
                    "SMS to=%s msg=%s".formatted(s.phone(), s.message().substring(0, Math.min(20, s.message().length())));
                case PushNotification p ->
                    "PUSH device=%s title=%s".formatted(p.deviceId(), p.title());
            };
            System.out.println("[SEND] " + description);
        };
    }

    public static void main(String[] args) {
        // instanceof pattern matching
        Object obj = 42;
        if (obj instanceof Integer i && i > 0) {
            System.out.println("Positive integer: " + i);
        }

        List<Object> mixed = List.of("hello", 42, 3.14, true, List.of(1,2,3));
        for (Object o : mixed) {
            String typed = switch (o) {
                case String s   -> "String of length " + s.length();
                case Integer i  -> "Integer: " + i;
                case Double d   -> "Double: " + d;
                case Boolean b  -> "Boolean: " + b;
                case List<?> l  -> "List of " + l.size() + " items";
                default         -> "Unknown: " + o.getClass().getSimpleName();
            };
            System.out.println(typed);
        }

        // Sealed class pattern matching
        List<Animal> animals = List.of(
            new Dog("Rex", "Labrador"),
            new Dog("Buddy", "Poodle"),
            new Cat("Whiskers", true),
            new Cat("Tom", false),
            new Bird("Tweety", true),
            new Bird("Pingu", false)
        );
        animals.stream().map(PatternMatchingDemo::describe).forEach(System.out::println);

        // Notification dispatch
        var sender = loggingSender();
        sender.send(new EmailNotification("alice@example.com", "Hello", "World"));
        sender.send(new SmsNotification("+1234567890", "Your OTP is 123456"));
        sender.send(new PushNotification("device-abc", "New message", "You have a message"));
    }
}
```

---

### 8.5 Switch Expressions — Java 14 (JEP 361)

#### 📖 Switch Expression vs Switch Statement

```java
// Old switch statement — fall-through, verbose, no value
String dayType;
switch (day) {
    case MONDAY: case TUESDAY: case WEDNESDAY: case THURSDAY: case FRIDAY:
        dayType = "Weekday";
        break;
    case SATURDAY: case SUNDAY:
        dayType = "Weekend";
        break;
    default:
        throw new IllegalArgumentException();
}

// Java 14+ switch expression — arrow syntax, no fall-through, yields value
String dayType = switch (day) {
    case MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY -> "Weekday";
    case SATURDAY, SUNDAY                             -> "Weekend";
};

// yield keyword — for multi-statement case arms
String description = switch (day) {
    case MONDAY -> "Start of the work week";
    case FRIDAY -> {
        String base = "End of the work week";
        yield base + " 🎉";  // yield in block
    }
    case SATURDAY, SUNDAY -> "Weekend!";
    default -> "Midweek";
};
```

#### 📖 Switch Completeness Rules

```java
// For switch expressions on reference types — need null/default handling
Object o = getSomething();
String result = switch (o) {
    case Integer i -> "int: " + i;
    case String s  -> "str: " + s;
    case null      -> "null";         // explicit null case (Java 21)
    default        -> "other";
};
```

#### 🧪 Full Runnable Code — Switch Expressions

```java
public class SwitchExpressionDemo {

    enum Planet { MERCURY, VENUS, EARTH, MARS, JUPITER, SATURN, URANUS, NEPTUNE }

    // Classic use: replace switch statements with expressions
    static double surfaceGravity(Planet p) {
        final double G = 6.67300E-11;
        return switch (p) {
            case MERCURY -> G * 3.303e+23 / (2.4397e6 * 2.4397e6);
            case VENUS   -> G * 4.869e+24 / (6.0518e6 * 6.0518e6);
            case EARTH   -> G * 5.976e+24 / (6.37814e6 * 6.37814e6);
            case MARS    -> G * 6.421e+23 / (3.3972e6 * 3.3972e6);
            case JUPITER -> G * 1.9e+27   / (7.1492e7 * 7.1492e7);
            case SATURN  -> G * 5.688e+26 / (6.0268e7 * 6.0268e7);
            case URANUS  -> G * 8.686e+25 / (2.5559e7 * 2.5559e7);
            case NEPTUNE -> G * 1.024e+26 / (2.4746e7 * 2.4746e7);
        };
    }

    // Multi-pattern case groups
    static String classify(int score) {
        return switch (score / 10) {  // integer division maps 0-9 → 0, 10-19 → 1 ...
            case 10, 9 -> "A";
            case 8     -> "B";
            case 7     -> "C";
            case 6     -> "D";
            default    -> "F";
        };
    }

    // Switch expression with block body and yield
    static String describeNumber(int n) {
        return switch (n) {
            case 0 -> "zero";
            case 1, 2, 3 -> "small positive";
            default -> {
                if (n < 0) yield "negative";
                else if (n < 100) yield "medium";
                else yield "large";
            }
        };
    }

    public static void main(String[] args) {
        for (Planet p : Planet.values()) {
            System.out.printf("%-8s gravity: %.2f m/s²%n", p, surfaceGravity(p));
        }

        int[] scores = {100, 95, 82, 75, 60, 45};
        for (int s : scores) {
            System.out.printf("Score %3d → Grade %s%n", s, classify(s));
        }

        int[] nums = {-5, 0, 2, 50, 200};
        for (int n : nums) {
            System.out.printf("%4d → %s%n", n, describeNumber(n));
        }
    }
}
```

---

### 8.6 Local Variable Type Inference — `var` (Java 10)

#### 📖 What var Is (and Isn't)

`var` is **not dynamic typing**. The type is inferred by the compiler at compile time from the right-hand side and is fixed. It is purely syntactic sugar — the bytecode is identical to using the explicit type.

```java
var name = "Alice";         // inferred as String — same bytecode as String name = "Alice";
var list = new ArrayList<String>();  // inferred as ArrayList<String>
var map  = new HashMap<String, List<Integer>>();  // avoids repetition

// ILLEGAL uses:
var x;                // no initializer — compiler cannot infer type
var x = null;         // null has no type
var x = {1, 2, 3};   // array initializer without explicit type
```

#### ✅ When to Use var

```java
// Good: obvious type from right-hand side
var employees = new ArrayList<Employee>();
var formatter = DateTimeFormatter.ofPattern("dd MMM yyyy");
var config    = Map.of("host", "localhost", "port", "8080");

// Good: long generic types
Map<String, Map<Integer, List<Employee>>> orgChart = new HashMap<>();
// ↓
var orgChart = new HashMap<String, Map<Integer, List<Employee>>>();

// Good: loop variables
for (var entry : map.entrySet()) {
    System.out.println(entry.getKey() + " → " + entry.getValue());
}

// Good: try-with-resources
try (var conn = dataSource.getConnection();
     var stmt = conn.prepareStatement(sql)) { ... }
```

#### ❌ When NOT to Use var

```java
// Bad: type is not obvious from right-hand side
var result = compute();   // what is compute()'s return type? Reader must look up.
var x = service.process(data);  // ambiguous

// Bad: widening to interface matters
var list = new ArrayList<String>();
list.add("a");
// Later: list.sort(null)  — only works because ArrayList, not List
// Should be: List<String> list = new ArrayList<>();  (program to interface)

// Bad: numeric literals
var x = 123;    // int? long? double? Use explicit type for clarity.
var y = 1.5;    // float or double?
```

---

### 8.7 Private Interface Methods — Java 9 (JEP 213)

#### 📖 Why Private Methods in Interfaces

Default methods caused code duplication when multiple default methods shared logic. Java 9 added private (and private static) methods to interfaces to allow shared helper code without exposing it.

```java
interface PaymentProcessor {

    // Abstract method
    boolean processPayment(double amount);

    // Default methods (public) sharing private helper
    default boolean processWithFee(double amount) {
        double total = addProcessingFee(amount);
        return processPayment(total);
    }

    default boolean processWithTax(double amount) {
        double total = addTax(amount);
        return processPayment(total);
    }

    // Private — not visible to implementing classes or external code
    private double addProcessingFee(double amount) {
        return amount * 1.029 + 0.30;  // Stripe-like fee: 2.9% + $0.30
    }

    private double addTax(double amount) {
        return amount * 1.08;  // 8% tax
    }

    // Private static — for shared static helpers
    private static void logTransaction(double amount, boolean success) {
        System.out.printf("[PAYMENT] %.2f → %s%n", amount, success ? "OK" : "FAILED");
    }
}
```

---

### 8.8 Common Mistakes — Java 9–17 Features

| Mistake | Symptom | Fix |
|---------|---------|-----|
| `var` in field declarations | Compile error | `var` is for local variables only |
| `var` with null | Compile error (`var x = null`) | Provide type: `String x = null` |
| Using text block without newline after `"""` | Compile error | Opening `"""` must be followed by a newline |
| `List.of()` with `null` | `NullPointerException` | Use `Arrays.asList()` for nullable collections |
| Forgetting `yield` in block switch arm | Compile error | Use `yield value;` in `{ }` case blocks |
| Non-permitted class implementing sealed interface | Compile error | Add class to `permits` clause |
| `non-sealed` class extending sealed without inheriting | Compile error | Must directly extend the sealed class |
| Mutable field in record | Pattern implies immutability | Records cannot have non-component instance fields |
| Calling `new Record(...)` and expecting defensive copy | No defensive copy by default | Override compact constructor to copy collections |

---

### 8.9 Java 9–17 Evolution Table

| Version | Feature | JEP |
|---------|---------|-----|
| Java 9 | Private interface methods | JEP 213 |
| Java 9 | `List.of`, `Set.of`, `Map.of` | JEP 269 |
| Java 9 | Module System (JPMS) | JEP 261 |
| Java 9 | `Stream.takeWhile`, `dropWhile`, `iterate(seed, pred, fn)` | JEP 269 |
| Java 10 | Local variable type inference (`var`) | JEP 286 |
| Java 10 | `List.copyOf`, `Set.copyOf`, `Map.copyOf` | JEP 269 |
| Java 11 | `String` methods: `isBlank()`, `strip()`, `lines()`, `repeat()` | JEP 330 |
| Java 12 | Switch expressions (preview) | JEP 325 |
| Java 13 | Text blocks (preview) | JEP 355 |
| Java 14 | Switch expressions (standard) | JEP 361 |
| Java 14 | Records (preview) | JEP 359 |
| Java 14 | `instanceof` pattern matching (preview) | JEP 305 |
| Java 15 | Text blocks (standard) | JEP 378 |
| Java 15 | Sealed classes (preview) | JEP 360 |
| Java 16 | Records (standard) | JEP 395 |
| Java 16 | `instanceof` pattern matching (standard) | JEP 394 |
| Java 16 | `Stream.toList()` | JEP 394 |
| Java 17 | Sealed classes (standard) | JEP 409 |
| Java 17 | Pattern matching for switch (preview) | JEP 406 |

---

### 8.10 Best Practices — Java 9–17

1. **Use records for all immutable data carriers** — stop writing POJOs with constructors, equals, hashCode, toString manually.
2. **Validate in the compact constructor** — don't trust callers to pass valid state.
3. **Use sealed classes to make domain models exhaustive** — replace `default:` fall-throughs in business logic with sealed type hierarchies.
4. **Switch expressions over switch statements** — no fall-through bugs, no missing breaks, returns a value cleanly.
5. **Text blocks for any multi-line string literal** — SQL, JSON, HTML, YAML in tests.
6. **`var` only where type is obvious** — when in doubt, write the explicit type.
7. **Prefer `Stream.toList()`** (Java 16) over `Collectors.toList()` — shorter and returns unmodifiable list.
8. **`List.copyOf()` in record compact constructors** — prevents callers from mutating collections after construction.
9. **Private interface methods** to DRY up default method implementations — don't repeat helper logic.
10. **Model state machines with sealed interfaces + pattern matching switch** — the compiler catches unhandled cases.

---

### 8.11 Interview Q&A — Java 9–17

**Q: What is the difference between a record and a final class?**  
A: Both are non-extensible. Records additionally auto-generate: canonical constructor, accessor methods (not getters), `equals()`, `hashCode()`, `toString()` — all based on the declared components. Records cannot have non-component instance fields. A final class gives full control; a record trades control for conciseness and semantics of a data carrier.

**Q: Can a record extend another class?**  
A: No. Records implicitly extend `java.lang.Record` and cannot extend any other class. They can implement any number of interfaces.

**Q: What is the difference between `sealed` and `final`?**  
A: `final` allows zero subclasses. `sealed` allows a specific, closed set of subclasses (listed in `permits`). Those permitted subclasses can themselves be `final`, `sealed`, or `non-sealed`. Sealed enables exhaustive pattern matching while still allowing a controlled hierarchy.

**Q: Why doesn't `switch` expression need a `default` case when used with sealed types?**  
A: The compiler knows the complete, finite set of permitted subtypes (from the `permits` clause). It can verify that all cases are handled. If all permitted types are covered, `default` is unnecessary — and if you add a new permitted type later, the compiler flags all unhandled switch expressions as errors.

**Q: What does `non-sealed` mean?**  
A: A class in a sealed hierarchy can declare itself `non-sealed`, reopening it for unrestricted extension. This lets you have a sealed base with some controlled subtypes and one open extension point. It breaks the exhaustiveness guarantee for that branch of the hierarchy.

**Q: What is the difference between a switch statement and a switch expression?**  
A: A switch expression produces a value; a switch statement does not. Switch expressions use `->` (arrow) syntax or `yield` to return values from block bodies. Arrow cases have no fall-through. Switch expressions require all cases to be covered (exhaustive). Switch statements use the old `:` syntax with `break`, allow fall-through, and don't return values.

**Q: Is `var` dynamically typed?**  
A: No. `var` is a compile-time feature. The compiler infers the concrete type from the initializer and uses that type for all subsequent operations. The bytecode is identical to writing the explicit type. Changing the initializer changes the inferred type — potentially causing compile errors elsewhere.

---

## PART 9 – JAVA 21 MODERN OOP FEATURES

> **Covers:** Pattern Matching for Switch (JEP 441), Record Patterns (JEP 440), Sequenced Collections (JEP 431), Virtual Threads / Project Loom (JEP 444), String Templates preview (JEP 430), Unnamed Classes (preview), Unnamed Patterns and Variables (JEP 443)

---

### 9.1 Pattern Matching for Switch — Java 21 (JEP 441)

#### 📖 Definition

Pattern matching in switch (finalized in Java 21) extends the switch expression/statement to support type patterns, guarded patterns, and null handling. It combines the exhaustiveness of sealed hierarchies with concise dispatch.

```java
// Java 21 — full pattern matching switch
static String format(Object obj) {
    return switch (obj) {
        case Integer i when i < 0  -> "negative int: " + i;
        case Integer i             -> "positive int: " + i;
        case String s when s.isEmpty() -> "(empty string)";
        case String s              -> "string: " + s;
        case Double d              -> "double: " + d;
        case int[] arr             -> "int array of length " + arr.length;
        case null                  -> "null";
        default                    -> "other: " + obj.getClass().getSimpleName();
    };
}
```

#### 📖 Guards — `when` Clause

```java
sealed interface Shape permits Circle, Rectangle, Triangle {}
record Circle(double radius)              implements Shape {}
record Rectangle(double w, double h)     implements Shape {}
record Triangle(double a, double b, double c) implements Shape {}

static String classify(Shape shape) {
    return switch (shape) {
        case Circle c when c.radius() > 100     -> "giant circle";
        case Circle c when c.radius() > 10      -> "large circle";
        case Circle c                            -> "small circle r=" + c.radius();
        case Rectangle r when r.w() == r.h()    -> "square " + r.w() + "×" + r.h();
        case Rectangle r                         -> "rectangle " + r.w() + "×" + r.h();
        case Triangle t when isEquilateral(t)   -> "equilateral triangle";
        case Triangle t                          -> "scalene triangle";
    };
}

static boolean isEquilateral(Triangle t) {
    return t.a() == t.b() && t.b() == t.c();
}
```

#### 📖 Null Handling in Switch

```java
// Before Java 21: switch on null threw NullPointerException
// Java 21: explicit null case
static void process(String s) {
    switch (s) {
        case null    -> System.out.println("Input is null");
        case ""      -> System.out.println("Input is empty");
        case "admin" -> System.out.println("Admin user");
        default      -> System.out.println("User: " + s);
    }
}
```

#### 🧪 Full Runnable Code — Pattern Matching Switch

```java
import java.util.*;

public class PatternSwitchDemo {

    sealed interface Expr permits Lit, Var, Add, Mul, Neg {}
    record Lit(double value)        implements Expr {}
    record Var(String name)         implements Expr {}
    record Add(Expr left, Expr right) implements Expr {}
    record Mul(Expr left, Expr right) implements Expr {}
    record Neg(Expr expr)           implements Expr {}

    static double eval(Expr expr, Map<String, Double> env) {
        return switch (expr) {
            case Lit(var v)             -> v;
            case Var(var name)          -> env.getOrDefault(name, 0.0);
            case Add(var l, var r)      -> eval(l, env) + eval(r, env);
            case Mul(var l, var r)      -> eval(l, env) * eval(r, env);
            case Neg(var e)             -> -eval(e, env);
        };
    }

    static String prettyPrint(Expr expr) {
        return switch (expr) {
            case Lit(var v)        -> String.valueOf(v);
            case Var(var name)     -> name;
            case Add(var l, var r) -> "(%s + %s)".formatted(prettyPrint(l), prettyPrint(r));
            case Mul(var l, var r) -> "(%s * %s)".formatted(prettyPrint(l), prettyPrint(r));
            case Neg(var e)        -> "(-%s)".formatted(prettyPrint(e));
        };
    }

    // Payment status machine — sealed + pattern matching
    sealed interface PaymentStatus permits PaymentStatus.Pending, PaymentStatus.Processing,
                                            PaymentStatus.Completed, PaymentStatus.Failed {}

    record Pending()                              implements PaymentStatus {}
    record Processing(String transactionId)       implements PaymentStatus {}
    record Completed(String txId, double amount)  implements PaymentStatus {}
    record Failed(String txId, String reason)     implements PaymentStatus {}

    static String statusMessage(PaymentStatus status) {
        return switch (status) {
            case Pending()                 -> "Waiting for payment...";
            case Processing(var txId)      -> "Processing transaction " + txId;
            case Completed(var txId, var amt) ->
                "Payment of $%.2f completed (tx: %s)".formatted(amt, txId);
            case Failed(var txId, var reason) ->
                "Payment failed: %s (tx: %s)".formatted(reason, txId);
        };
    }

    public static void main(String[] args) {
        // Expression AST
        // Expression: (x + 2) * (y - 1)
        Expr expr = new Mul(
            new Add(new Var("x"), new Lit(2)),
            new Add(new Var("y"), new Neg(new Lit(1)))
        );

        System.out.println("Expression: " + prettyPrint(expr));
        Map<String, Double> env = Map.of("x", 3.0, "y", 5.0);
        System.out.println("Result (x=3, y=5): " + eval(expr, env));  // (3+2)*(5-1) = 20.0

        // Payment state machine
        List<PaymentStatus> states = List.of(
            new Pending(),
            new Processing("tx-001"),
            new Completed("tx-001", 99.99),
            new Failed("tx-002", "Insufficient funds")
        );
        states.stream().map(PatternSwitchDemo::statusMessage).forEach(System.out::println);

        // Mixed types in switch
        List<Object> values = List.of(42, "hello", 3.14, List.of(1,2,3), null, true);
        for (Object v : values) {
            String desc = switch (v) {
                case Integer i when i > 0   -> "positive int " + i;
                case Integer i              -> "non-positive int " + i;
                case String s when !s.isEmpty() -> "non-empty string: " + s;
                case String s               -> "empty string";
                case Double d               -> "double: " + d;
                case List<?> l              -> "list of " + l.size();
                case null                   -> "null value";
                default                     -> "other: " + v;
            };
            System.out.println(desc);
        }
    }
}
```

---

### 9.2 Record Patterns — Java 21 (JEP 440)

#### 📖 Definition

Record patterns extend pattern matching to **deconstruct** records inline — extracting their components directly in a `instanceof` check or switch arm.

```java
// Without record patterns (Java 16)
if (obj instanceof Point p) {
    int x = p.x();
    int y = p.y();
    System.out.println(x + ", " + y);
}

// With record patterns (Java 21)
if (obj instanceof Point(int x, int y)) {
    System.out.println(x + ", " + y);  // x and y extracted directly
}

// Nested record patterns
record ColoredPoint(Point point, Color color) {}
record Point(int x, int y) {}

if (obj instanceof ColoredPoint(Point(int x, int y), Color c)) {
    System.out.println("x=" + x + " y=" + y + " color=" + c);  // deeply destructured
}
```

#### 📖 Record Patterns in Switch

```java
sealed interface Shape permits Circle, Rectangle {}
record Circle(double radius) implements Shape {}
record Rectangle(double width, double height) implements Shape {}

static double area(Shape s) {
    return switch (s) {
        case Circle(var r)        -> Math.PI * r * r;
        case Rectangle(var w, var h) -> w * h;
    };
}

// Nested deconstruction in switch
record Order(Customer customer, List<Item> items, Money total) {}
record Customer(String name, String email) {}

static String summarize(Object obj) {
    return switch (obj) {
        case Order(Customer(var name, var email), var items, var total) ->
            "Order for %s (%s): %d items, total %s".formatted(name, email, items.size(), total);
        case Customer(var name, var email) ->
            "Customer: %s <%s>".formatted(name, email);
        default -> obj.toString();
    };
}
```

#### 🧪 Full Runnable Code — Record Patterns

```java
import java.util.*;
import java.util.stream.*;

public class RecordPatternsDemo {

    record Point(double x, double y) {}
    record Line(Point start, Point end) {}
    record BoundingBox(Point topLeft, Point bottomRight) {}

    sealed interface GeoShape permits GeoPoint, GeoLine, GeoPolygon {}
    record GeoPoint(Point location)            implements GeoShape {}
    record GeoLine(Line line)                  implements GeoShape {}
    record GeoPolygon(List<Point> vertices)    implements GeoShape {}

    static double length(Line line) {
        // Record pattern destructuring
        return switch (line) {
            case Line(Point(var x1, var y1), Point(var x2, var y2)) -> {
                double dx = x2 - x1;
                double dy = y2 - y1;
                yield Math.sqrt(dx * dx + dy * dy);
            }
        };
    }

    static String describe(GeoShape shape) {
        return switch (shape) {
            case GeoPoint(Point(var x, var y)) ->
                "Point at (%.1f, %.1f)".formatted(x, y);
            case GeoLine(Line(Point(var x1, var y1), Point(var x2, var y2))) ->
                "Line from (%.1f,%.1f) to (%.1f,%.1f), length=%.2f"
                    .formatted(x1, y1, x2, y2, Math.sqrt((x2-x1)*(x2-x1) + (y2-y1)*(y2-y1)));
            case GeoPolygon(var verts) ->
                "Polygon with %d vertices".formatted(verts.size());
        };
    }

    public static void main(String[] args) {
        var p1 = new Point(0, 0);
        var p2 = new Point(3, 4);
        var line = new Line(p1, p2);

        System.out.println("Length: " + length(line));  // 5.0

        // instanceof with record pattern
        Object obj = new Line(new Point(1, 2), new Point(4, 6));
        if (obj instanceof Line(Point(var x1, var y1), Point(var x2, var y2))) {
            System.out.printf("Line: (%s,%s)→(%s,%s)%n", x1, y1, x2, y2);
        }

        // Mixed geo shapes
        List<GeoShape> shapes = List.of(
            new GeoPoint(new Point(1, 2)),
            new GeoLine(new Line(new Point(0, 0), new Point(3, 4))),
            new GeoPolygon(List.of(
                new Point(0,0), new Point(1,0), new Point(1,1), new Point(0,1)
            ))
        );
        shapes.stream().map(RecordPatternsDemo::describe).forEach(System.out::println);

        // Nested record patterns with var
        record Pair<A, B>(A first, B second) {}
        List<Pair<String, Integer>> pairs = List.of(
            new Pair<>("alice", 90),
            new Pair<>("bob",   75),
            new Pair<>("carol", 88)
        );
        for (var pair : pairs) {
            if (pair instanceof Pair(var name, var score) && score >= 85) {
                System.out.println(name + " passed with " + score);
            }
        }
    }
}
```

---

### 9.3 Sequenced Collections — Java 21 (JEP 431)

#### 📖 Definition

Java 21 introduces three new interfaces to provide uniform access to **first/last elements** across ordered collections:

```
java.util.SequencedCollection<E>
  ├── methods: getFirst(), getLast(), addFirst(e), addLast(e),
  │            removeFirst(), removeLast(), reversed()
  └── implemented by: ArrayList, LinkedList, ArrayDeque, TreeSet, LinkedHashSet ...

java.util.SequencedSet<E> extends SequencedCollection<E>, Set<E>
  └── implemented by: LinkedHashSet, TreeSet

java.util.SequencedMap<K,V>
  ├── methods: firstEntry(), lastEntry(), putFirst(k,v), putLast(k,v),
  │            pollFirstEntry(), pollLastEntry(), reversed(),
  │            sequencedKeySet(), sequencedValues(), sequencedEntrySet()
  └── implemented by: LinkedHashMap, TreeMap
```

#### 📖 Why This Matters

Before Java 21, getting the first/last element required different code for different types:

```java
// Java < 21 — inconsistent API
List<String> list = new ArrayList<>(List.of("a","b","c"));
String first = list.get(0);                   // ArrayList
String last  = list.get(list.size() - 1);    // ArrayList

Deque<String> deque = new ArrayDeque<>(List.of("a","b","c"));
String firstD = deque.peekFirst();            // Deque
String lastD  = deque.peekLast();             // Deque

LinkedHashSet<String> set = new LinkedHashSet<>(List.of("a","b","c"));
String firstS = set.iterator().next();        // Iterator hack!
String lastS  = ???;                          // No direct API before Java 21!
```

```java
// Java 21 — uniform API across all sequenced collections
SequencedCollection<String> list   = new ArrayList<>(List.of("a","b","c"));
SequencedCollection<String> deque  = new ArrayDeque<>(List.of("a","b","c"));
SequencedSet<String>        lhSet  = new LinkedHashSet<>(Set.of("a","b","c"));
SequencedMap<String,Integer> map   = new LinkedHashMap<>();

// Same API everywhere:
list.getFirst();   list.getLast();   list.reversed();
deque.getFirst();  deque.getLast();  deque.reversed();
lhSet.getFirst();  lhSet.getLast();  lhSet.reversed();
map.firstEntry();  map.lastEntry();  map.reversed();
```

#### 🧪 Full Runnable Code — Sequenced Collections

```java
import java.util.*;

public class SequencedCollectionsDemo {

    public static void main(String[] args) {
        sequencedList();
        sequencedDeque();
        sequencedSet();
        sequencedMap();
    }

    static void sequencedList() {
        List<String> list = new ArrayList<>(List.of("first","second","third","fourth"));

        System.out.println("First: " + list.getFirst());  // first
        System.out.println("Last:  " + list.getLast());   // fourth

        list.addFirst("zeroth");   // inserts at position 0
        list.addLast("fifth");     // appends at end
        System.out.println("After add: " + list);

        list.removeFirst();  // removes "zeroth"
        list.removeLast();   // removes "fifth"
        System.out.println("After remove: " + list);

        // reversed() — returns a view, not a copy
        List<String> reversed = list.reversed();
        System.out.println("Reversed: " + reversed);
        // Mutations on reversed are reflected in original:
        reversed.addFirst("new-last");
        System.out.println("Original after reverse.addFirst: " + list);
    }

    static void sequencedDeque() {
        Deque<Integer> deque = new ArrayDeque<>(List.of(1,2,3,4,5));

        // Now deque implements SequencedCollection:
        System.out.println("First: " + deque.getFirst());  // 1
        System.out.println("Last:  " + deque.getLast());   // 5
        System.out.println("Reversed: " + deque.reversed());
    }

    static void sequencedSet() {
        // LinkedHashSet preserves insertion order
        SequencedSet<String> set = new LinkedHashSet<>(List.of("apple","banana","cherry","date"));

        System.out.println("First: " + set.getFirst());  // apple
        System.out.println("Last:  " + set.getLast());   // date

        set.addFirst("avocado");  // insertion at front (LinkedHashSet)
        set.addLast("elderberry");
        System.out.println("Set: " + set);

        // TreeSet — sorted, so "first" = smallest, "last" = largest
        SequencedSet<Integer> sorted = new TreeSet<>(Set.of(3,1,4,1,5,9,2,6));
        System.out.println("TreeSet first: " + sorted.getFirst());  // 1
        System.out.println("TreeSet last:  " + sorted.getLast());   // 9
    }

    static void sequencedMap() {
        SequencedMap<String, Integer> map = new LinkedHashMap<>();
        map.put("one", 1);
        map.put("two", 2);
        map.put("three", 3);
        map.put("four", 4);

        System.out.println("First entry: " + map.firstEntry());  // one=1
        System.out.println("Last entry:  " + map.lastEntry());   // four=4

        map.putFirst("zero", 0);   // inserts at front
        map.putLast("five", 5);    // inserts at back
        System.out.println("Map: " + map);

        var polled = map.pollFirstEntry();
        System.out.println("Polled: " + polled);  // zero=0

        // reversed() view
        SequencedMap<String, Integer> rev = map.reversed();
        System.out.println("Reversed first: " + rev.firstEntry());  // five=5
    }
}
```

---

### 9.4 Virtual Threads — Java 21 (JEP 444, Project Loom)

#### 📖 Definition

**Virtual threads** are lightweight threads managed by the JVM (not the OS). They have near-zero cost to create and block, enabling millions of concurrent tasks without thread pool sizing gymnastics.

```
Platform thread:    maps 1:1 to an OS thread
                    stack ≈ 1 MB default
                    blocking = OS thread blocked (expensive)
                    typical JVM: hundreds to a few thousand

Virtual thread:     managed by JVM scheduler (ForkJoinPool internally)
                    stack starts tiny (≈ 200 bytes), grows as needed (heap)
                    blocking = virtual thread unmounted, carrier thread freed
                    typical JVM: millions
```

#### 🏭 JVM Deep Dive — How Virtual Threads Work

```
Virtual thread lifecycle:
  1. Created: Thread.ofVirtual().start(runnable)
  2. Scheduled on a carrier thread (platform thread from ForkJoinPool)
  3. When virtual thread blocks (I/O, sleep, lock):
       a. JVM "unmounts" virtual thread from carrier
       b. Captures its stack to heap (continuation)
       c. Carrier thread is freed for other virtual threads
  4. When block completes:
       a. Virtual thread is rescheduled on any available carrier
       b. Stack is restored from heap

Result: 1 platform thread can run THOUSANDS of virtual threads interleaved.

Pinning (limitation):
  - Virtual thread cannot be unmounted if it holds a synchronized monitor
  - Or if it calls a native method
  - In these cases, carrier thread is blocked (same as platform thread)
  - Fix: use java.util.concurrent.locks.ReentrantLock instead of synchronized
```

#### 📖 Creating Virtual Threads

```java
// Method 1: Thread.ofVirtual()
Thread vt = Thread.ofVirtual().name("my-vt").start(() -> {
    System.out.println("Running in: " + Thread.currentThread());
});

// Method 2: Thread.startVirtualThread() (convenience)
Thread vt2 = Thread.startVirtualThread(() -> System.out.println("Hello from virtual!"));

// Method 3: ExecutorService with virtual threads (best for structured use)
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 1_000_000; i++) {
        final int task = i;
        executor.submit(() -> processRequest(task));
    }
}  // auto-closes, waits for all tasks

// Method 4: Factory
ThreadFactory vtFactory = Thread.ofVirtual().factory();
Thread vt3 = vtFactory.newThread(runnable);
```

#### 🧪 Full Runnable Code — Virtual Threads

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;
import java.util.*;
import java.time.*;

public class VirtualThreadDemo {

    public static void main(String[] args) throws Exception {
        compareCreationCost();
        structuredConcurrency();
        webServerSimulation();
    }

    static void compareCreationCost() throws InterruptedException {
        int count = 10_000;

        // Platform threads — limited by OS
        long t = System.currentTimeMillis();
        var platThreads = new ArrayList<Thread>(count);
        for (int i = 0; i < count; i++) {
            var thread = new Thread(() -> {
                try { Thread.sleep(100); } catch (InterruptedException e) {}
            });
            thread.start();
            platThreads.add(thread);
        }
        for (var th : platThreads) th.join();
        System.out.printf("Platform threads (%d): %d ms%n", count, System.currentTimeMillis() - t);

        // Virtual threads — near-zero cost
        t = System.currentTimeMillis();
        var virtThreads = new ArrayList<Thread>(count);
        for (int i = 0; i < count; i++) {
            var thread = Thread.ofVirtual().start(() -> {
                try { Thread.sleep(100); } catch (InterruptedException e) {}
            });
            virtThreads.add(thread);
        }
        for (var th : virtThreads) th.join();
        System.out.printf("Virtual threads  (%d): %d ms%n", count, System.currentTimeMillis() - t);
    }

    // Simulating concurrent HTTP requests
    static void webServerSimulation() throws InterruptedException {
        int requestCount = 1000;
        AtomicInteger completed = new AtomicInteger(0);
        AtomicInteger failed    = new AtomicInteger(0);

        long start = System.currentTimeMillis();
        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < requestCount; i++) {
                final int reqId = i;
                executor.submit(() -> {
                    try {
                        // Simulate I/O-bound work (DB query, HTTP call)
                        Thread.sleep(ThreadLocalRandom.current().nextInt(10, 50));
                        completed.incrementAndGet();
                    } catch (InterruptedException e) {
                        failed.incrementAndGet();
                        Thread.currentThread().interrupt();
                    }
                });
            }
        }

        long elapsed = System.currentTimeMillis() - start;
        System.out.printf("Handled %d requests in %d ms (failed: %d)%n",
            completed.get(), elapsed, failed.get());
    }

    // Structured concurrency pattern (Java 21 preview — shown conceptually)
    static void structuredConcurrency() throws Exception {
        // Fetch user and orders concurrently, combine result
        // Without StructuredTaskScope — manual approach with virtual threads:
        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            var userFuture  = executor.submit(() -> fetchUser("user-1"));
            var orderFuture = executor.submit(() -> fetchOrders("user-1"));

            String user   = userFuture.get(5, TimeUnit.SECONDS);
            String orders = orderFuture.get(5, TimeUnit.SECONDS);
            System.out.println("User: " + user + ", Orders: " + orders);
        }
    }

    // Simulate I/O-bound operations
    static String fetchUser(String id) throws InterruptedException {
        Thread.sleep(20);  // simulate DB query
        return "Alice";
    }

    static String fetchOrders(String userId) throws InterruptedException {
        Thread.sleep(30);  // simulate DB query
        return "[order-1, order-2]";
    }
}
```

---

### 9.5 Unnamed Patterns and Variables — Java 21 (JEP 443)

#### 📖 Definition

**Unnamed patterns** (`_`) allow ignoring components in record patterns or unused pattern variables when only the type check matters. **Unnamed variables** (`_`) are local variables that are intentionally unused.

```java
// Unnamed variable — intentionally ignored
try {
    riskyOperation();
} catch (Exception _) {  // don't care about the exception object
    System.out.println("Operation failed");
}

// Unnamed in enhanced for — need index but not element
for (int i = 0, _ = processItem(items.get(i)); i < items.size(); i++) { }

// Unnamed in switch — match type, ignore components
Object obj = new Point(1, 2);
switch (obj) {
    case Point _          -> System.out.println("It's a point (don't care which)");
    case Circle(var r)    -> System.out.println("Circle r=" + r);
    default               -> System.out.println("Other");
}

// Unnamed in record pattern — extract only some components
if (obj instanceof ColoredPoint(Point(var x, _), var color)) {
    System.out.println("x=" + x + " color=" + color);  // y is ignored
}

// Multiple unnamed variables in same scope (allowed — each _ is independent)
try {
    foo();
} catch (IOException _) {
    log("IO");
} catch (SQLException _) {
    log("SQL");
}
```

---

### 9.6 String Templates — Java 21 Preview (JEP 430)

> **Note:** String Templates were a preview feature in Java 21 and were not finalized in Java 22/23. This shows the preview API for awareness; use `String.formatted()` or text blocks in production until the feature is finalized.

#### 📖 Concept

String Templates provide safe, composable string interpolation via **template processors**:

```java
// Preview syntax (may change in future versions)
String name = "Alice";
int age = 30;

// STR processor (basic interpolation)
String greeting = STR."Hello, \{name}! You are \{age} years old.";
// Result: "Hello, Alice! You are 30 years old."

// Multi-line
String json = STR."""
        {
          "name": "\{name}",
          "age": \{age}
        }
        """;

// FMT processor (like printf)
double price = 9.99;
String formatted = FMT."Price: $%.2f\{price}";
// Result: "Price: $9.99"
```

**Why safer than concatenation:**
- Template processors can validate, sanitize, or transform output (e.g., SQL escaping)
- A SQL processor could reject injection attempts at compile/runtime
- Custom processors enable type-safe DSLs

---

### 9.7 Key Java 21 OOP Impact Summary

#### 📖 The Pattern Matching Trio

Java 21 completes the **pattern matching trinity**:

```
1. Pattern matching instanceof (Java 16) — test + bind
   obj instanceof String s

2. Pattern matching switch (Java 21)     — dispatch + bind
   switch(shape) { case Circle(var r) -> ... }

3. Record patterns (Java 21)             — deconstruct + bind
   case Point(var x, var y) -> ...

Together they replace: instanceof + cast, visitor pattern, getters chain,
                        if-else chains, type-unsafe dispatch
```

#### 🧪 Full Runnable Code — Java 21 OOP Showcase

```java
import java.util.*;
import java.util.stream.*;

public class Java21Showcase {

    // Rich domain model using all Java 21 features
    sealed interface Vehicle permits Vehicle.Car, Vehicle.Truck, Vehicle.Motorcycle,
                                      Vehicle.ElectricCar {}

    record Car(String make, String model, int year, int horsepower)
        implements Vehicle {}
    record Truck(String make, String model, double payloadTons)
        implements Vehicle {}
    record Motorcycle(String make, String model, boolean hasSidecar)
        implements Vehicle {}
    record ElectricCar(String make, String model, int rangeKm, int chargePercent)
        implements Vehicle {}

    // Insurance premium calculation — exhaustive, no default
    static double calculatePremium(Vehicle v) {
        return switch (v) {
            // Record patterns with guards
            case ElectricCar(_, _, var range, var charge) when charge < 20 ->
                50.0;  // low charge discount (less likely to be on road)
            case ElectricCar(_, _, var range, _) when range > 500 ->
                200.0 + range * 0.1;  // long range = more driving = higher risk
            case ElectricCar ec ->
                150.0;
            case Car c when c.year() < 2000 ->
                c.horsepower() * 0.5 + 100;  // old cars: hp-based
            case Car(_, _, var year, var hp) when hp > 300 ->
                hp * 0.8;  // high performance surcharge
            case Car c ->
                c.horsepower() * 0.3 + 50;
            case Truck(_, _, var payload) when payload > 10 ->
                payload * 30 + 200;  // heavy truck surcharge
            case Truck t ->
                t.payloadTons() * 20 + 100;
            case Motorcycle(_, _, var sidecar) ->
                sidecar ? 180.0 : 120.0;  // sidecar = safer
        };
    }

    // Fleet report using Sequenced Collections + Streams + Pattern Matching
    static void generateFleetReport(List<Vehicle> fleet) {
        System.out.println("=== Fleet Report ===");
        System.out.printf("Total vehicles: %d%n", fleet.size());
        System.out.printf("First registered: %s%n", fleet.getFirst());
        System.out.printf("Last registered:  %s%n", fleet.getLast());

        // Group by type using pattern matching
        var grouped = fleet.stream().collect(Collectors.groupingBy(v -> switch (v) {
            case Car _          -> "Car";
            case Truck _        -> "Truck";
            case Motorcycle _   -> "Motorcycle";
            case ElectricCar _  -> "Electric";
        }));
        grouped.forEach((type, vehicles) ->
            System.out.printf("  %-12s: %d units%n", type, vehicles.size()));

        // Total premium
        double total = fleet.stream().mapToDouble(Java21Showcase::calculatePremium).sum();
        System.out.printf("Total annual premium: $%.2f%n", total);

        // Highest-risk vehicle
        fleet.stream()
            .max(Comparator.comparingDouble(Java21Showcase::calculatePremium))
            .ifPresent(v -> System.out.println("Highest risk: " + v));
    }

    public static void main(String[] args) {
        // Use SequencedCollection (Java 21)
        SequencedCollection<Vehicle> fleet = new ArrayList<>(List.of(
            new Car("Toyota", "Camry",       2020, 203),
            new Truck("Ford", "F-150",        5.0),
            new ElectricCar("Tesla", "Model 3", 576, 85),
            new Motorcycle("Harley", "Sportster", false),
            new Car("Ferrari", "488",        2022, 660),
            new ElectricCar("Rivian", "R1T", 320, 15),
            new Car("Honda",  "Civic",       1998, 106),
            new Truck("Mack", "Anthem",      20.0)
        ));

        generateFleetReport(fleet);

        System.out.println("\n=== Individual Premiums ===");
        fleet.forEach(v -> {
            String type = switch (v) {
                case Car(var make, var model, _, _)     -> make + " " + model;
                case Truck(var make, var model, _)      -> make + " " + model + " (truck)";
                case Motorcycle(var make, var model, _) -> make + " " + model + " (moto)";
                case ElectricCar(var make, var model, _, _) -> make + " " + model + " (EV)";
            };
            System.out.printf("  %-25s → $%.2f/yr%n", type, calculatePremium(v));
        });

        // Pattern matching with unnamed variables
        fleet.forEach(v -> {
            if (v instanceof ElectricCar(_, _, var range, var charge) && charge < 30) {
                System.out.printf("LOW BATTERY ALERT: %s - only %d%% charge (range: %d km)%n",
                    v.getClass().getSimpleName(), charge, range);
            }
        });
    }
}
```

---

### 9.8 Common Mistakes — Java 21

| Mistake | Symptom | Fix |
|---------|---------|-----|
| Pattern matching switch without `default` on non-sealed type | Compile error | Add `default` case for open hierarchies |
| Using `synchronized` in virtual thread code | Carrier thread pinning, defeats virtual thread benefit | Use `ReentrantLock` instead of `synchronized` |
| Thread-local variables in virtual threads | Memory waste (millions of VTs × ThreadLocal) | Use method parameters or scoped values (JEP 446) |
| Expecting `sequential` behavior from parallel virtual threads | Race conditions | Virtual threads don't change thread safety rules |
| Record pattern with wrong component count | Compile error | Match exact record component count |
| Using unnamed `_` before Java 21 | Compile error | `_` as local variable name was deprecated in Java 9, illegal Java 16+, official in Java 21 |
| String Template STR. without `--enable-preview` | Compile error | String templates require preview flag in Java 21 |

---

### 9.9 Java 18–21 Evolution Table

| Version | Feature | JEP | Status |
|---------|---------|-----|--------|
| Java 18 | UTF-8 by default | JEP 400 | Standard |
| Java 18 | Simple Web Server | JEP 408 | Standard |
| Java 19 | Virtual Threads (preview) | JEP 425 | Preview |
| Java 19 | Structured Concurrency (preview) | JEP 428 | Preview |
| Java 19 | Record Patterns (preview) | JEP 405 | Preview |
| Java 20 | Scoped Values (preview) | JEP 429 | Preview |
| Java 21 | **Virtual Threads** | JEP 444 | **Standard** |
| Java 21 | **Record Patterns** | JEP 440 | **Standard** |
| Java 21 | **Pattern Matching for Switch** | JEP 441 | **Standard** |
| Java 21 | **Sequenced Collections** | JEP 431 | **Standard** |
| Java 21 | String Templates (preview) | JEP 430 | Preview |
| Java 21 | Unnamed Patterns and Variables | JEP 443 | Preview |
| Java 21 | Unnamed Classes (preview) | JEP 445 | Preview |
| Java 21 | Structured Concurrency (preview) | JEP 453 | Preview |
| Java 21 | Scoped Values (preview) | JEP 446 | Preview |

---

### 9.10 Best Practices — Java 21

1. **Use virtual threads for I/O-bound concurrent work** — replace thread pools sized for throughput with `Executors.newVirtualThreadPerTaskExecutor()`.
2. **Avoid `synchronized` in virtual thread code** — use `ReentrantLock` to prevent carrier thread pinning.
3. **Use `SequencedCollection` as the declared type** when you need guaranteed ordering + first/last access.
4. **Combine sealed interfaces + record patterns + switch** for exhaustive, type-safe domain modeling.
5. **Replace visitor pattern with sealed + pattern matching switch** — same exhaustiveness, no boilerplate.
6. **Use unnamed `_` to signal intentionally unused variables** — improves readability of catch blocks and record patterns.
7. **Avoid `ThreadLocal` in virtual threads at scale** — millions of virtual threads × ThreadLocal = heap explosion; prefer method parameters.
8. **Test virtual thread code with JFR** — use Java Flight Recorder to detect pinning (mount/unmount events).
9. **Use `Thread.ofVirtual().name("prefix-", counter)` for named virtual threads** — makes debugging easier.
10. **Pattern matching switch replaces `if-instanceof-cast` chains** — always prefer switch when dispatching on multiple types.

---

### 9.11 Interview Q&A — Java 21

**Q: What is the difference between a platform thread and a virtual thread?**  
A: A platform thread is a thin wrapper around an OS thread — creating 1,000 platform threads creates 1,000 OS threads (expensive, limited by OS). A virtual thread is managed by the JVM: when it blocks (I/O, sleep), the JVM unmounts it from its carrier platform thread and stores its stack on the heap, freeing the carrier for other work. This allows millions of virtual threads on a handful of platform threads.

**Q: What is "carrier thread pinning" and how do you avoid it?**  
A: Pinning occurs when a virtual thread cannot be unmounted from its carrier — when it holds a `synchronized` monitor or calls a native method. While pinned, the carrier thread is blocked (same cost as platform thread blocking). Avoid pinning by replacing `synchronized` blocks/methods with `java.util.concurrent.locks.ReentrantLock`, which the JVM can unmount through.

**Q: What is an exhaustive switch expression?**  
A: A switch expression that covers every possible case so the compiler can verify no path produces no value. For `enum` types: all enum constants must be covered. For sealed types: all permitted subtypes. For `Object`: requires `default`. The compiler errors if coverage is incomplete — no silent fall-through to null.

**Q: What is the difference between record patterns and regular patterns in switch?**  
A: A regular type pattern (`case Circle c`) matches the type and binds the object to `c`. A record pattern (`case Circle(var r)`) additionally deconstructs the record, extracting its components (`r = circle.radius()`) directly — no manual accessor calls needed. Record patterns can be nested for deep deconstruction.

**Q: Why were Sequenced Collections added in Java 21?**  
A: Before Java 21, there was no common interface for "ordered collection with efficient first/last access." `List` had `get(0)` and `get(size()-1)`. `Deque` had `peekFirst()`/`peekLast()`. `LinkedHashSet` had no direct first/last API. `SequencedCollection` provides a uniform API so generic algorithms can work with any ordered collection regardless of its concrete type.

**Q: Can virtual threads improve CPU-bound performance?**  
A: No. Virtual threads help with I/O-bound concurrency — they eliminate the cost of blocking. For CPU-bound work (computations, algorithms), the bottleneck is CPU cores, not thread count. Parallel streams (ForkJoinPool) or `CompletableFuture` with a fixed platform thread pool remain the right tool for CPU-bound parallelism.

**Q: What is the purpose of `sealed` + `record` + `switch` as a combination?**  
A: They form a **functional, type-safe ADT (Algebraic Data Type) system** in Java. `sealed` defines the closed set of types. `record` makes each type a concise, immutable data carrier. Pattern matching `switch` provides exhaustive, compiler-verified dispatch over the hierarchy. Together they eliminate: null checks, unchecked casts, visitor boilerplate, and unhandled case bugs — the same benefits Haskell/Scala data types provide, in Java OOP style.

---

## PART 10 – OOP DESIGN PRINCIPLES

> **Covers:** SOLID (all 5, with violations and fixes), DRY/KISS/YAGNI, Composition over Inheritance, Dependency Injection, Immutability Design

---

### 10.1 SOLID Principles — Deep Dive

#### 📖 S — Single Responsibility Principle (SRP)

> A class should have only one reason to change.

One class = one responsibility = one stakeholder who can request changes.

#### ❌ Bad Code — SRP Violation

```java
// This class has 4 reasons to change:
// 1. Business rules for user validation
// 2. Database schema changes
// 3. Email format changes
// 4. Report format changes
class User {
    private String name, email;

    public boolean isValid() {
        return name != null && email.contains("@");  // validation rule
    }

    public void save() {
        // SQL — database concern
        System.out.println("INSERT INTO users VALUES ('" + name + "', '" + email + "')");
    }

    public void sendWelcomeEmail() {
        // Email concern
        System.out.println("Sending email to: " + email);
    }

    public String toHtmlReport() {
        return "<tr><td>" + name + "</td><td>" + email + "</td></tr>";
    }
}
```

#### ✅ Good Code — SRP Applied

```java
record User(String name, String email) {}

class UserValidator {
    public boolean isValid(User u) {
        return u.name() != null && !u.name().isBlank()
            && u.email() != null && u.email().contains("@");
    }
}

class UserRepository {
    public void save(User u) {
        System.out.println("INSERT INTO users VALUES ('" + u.name() + "', '" + u.email() + "')");
    }
}

class UserEmailService {
    public void sendWelcome(User u) {
        System.out.println("Sending welcome email to: " + u.email());
    }
}

class UserReportFormatter {
    public String toHtml(User u) {
        return "<tr><td>" + u.name() + "</td><td>" + u.email() + "</td></tr>";
    }
}
```

---

#### 📖 O — Open/Closed Principle (OCP)

> Software entities should be open for extension, closed for modification.

Add new behavior by adding new code, not by changing existing tested code.

#### ❌ Bad Code — OCP Violation

```java
class DiscountCalculator {
    // Must modify this method every time a new customer type is added
    public double calculateDiscount(String customerType, double price) {
        return switch (customerType) {
            case "REGULAR"   -> price * 0.0;
            case "PREMIUM"   -> price * 0.10;
            case "VIP"       -> price * 0.20;
            // Adding "EMPLOYEE" requires modifying this class:
            case "EMPLOYEE"  -> price * 0.30;
            default          -> throw new IllegalArgumentException("Unknown: " + customerType);
        };
    }
}
```

#### ✅ Good Code — OCP Applied

```java
@FunctionalInterface
interface DiscountStrategy {
    double calculate(double price);
}

// Add new customer types by creating new classes — no modification needed
enum CustomerType implements DiscountStrategy {
    REGULAR  { @Override public double calculate(double p) { return 0;        } },
    PREMIUM  { @Override public double calculate(double p) { return p * 0.10; } },
    VIP      { @Override public double calculate(double p) { return p * 0.20; } },
    EMPLOYEE { @Override public double calculate(double p) { return p * 0.30; } };
}

class PriceCalculator {
    public double finalPrice(double price, DiscountStrategy strategy) {
        return price - strategy.calculate(price);  // never changes
    }
}
```

---

#### 📖 L — Liskov Substitution Principle (LSP)

> Objects of a subclass must be substitutable for objects of the superclass without altering the correctness of the program.

If code works with `Base`, it must work with `Derived` — derived types must STRENGTHEN, never WEAKEN, the contract.

#### ❌ Bad Code — LSP Violation (The Rectangle/Square Problem)

```java
class Rectangle {
    protected int width, height;
    public void setWidth(int w)  { this.width  = w; }
    public void setHeight(int h) { this.height = h; }
    public int area() { return width * height; }
}

// Violates LSP: Square overrides setters to maintain invariant,
// but this breaks code that works with Rectangle
class Square extends Rectangle {
    @Override public void setWidth(int w)  { width = height = w; }
    @Override public void setHeight(int h) { width = height = h; }
}

// Client code — works for Rectangle but fails for Square
void resize(Rectangle r) {
    r.setWidth(5);
    r.setHeight(4);
    assert r.area() == 20;  // FAILS for Square: area is 16 (4×4), not 20
}
```

#### ✅ Good Code — LSP Applied

```java
// Don't use inheritance when invariants conflict
sealed interface Shape permits Rectangle, Square {}

record Rectangle(int width, int height) implements Shape {
    public int area() { return width * height; }
}

record Square(int side) implements Shape {
    public int area() { return side * side; }
}

// Or use a common interface with minimal contract
interface Resizable {
    Shape withWidth(int w);
    Shape withHeight(int h);
}
```

---

#### 📖 I — Interface Segregation Principle (ISP)

> Clients should not be forced to depend on interfaces they do not use.

Many small, specific interfaces > one large general interface.

#### ❌ Bad Code — ISP Violation

```java
// Fat interface — every implementer must implement every method
interface Worker {
    void work();
    void eat();
    void sleep();
    void drive();  // robots can't drive!
    void getMarried();  // AI workers can't marry!
}

class Robot implements Worker {
    @Override public void work() { /* ok */ }
    @Override public void eat()  { throw new UnsupportedOperationException(); }  // forced!
    @Override public void sleep(){ throw new UnsupportedOperationException(); }  // forced!
    @Override public void drive(){ throw new UnsupportedOperationException(); }  // forced!
    @Override public void getMarried() { throw new UnsupportedOperationException(); }
}
```

#### ✅ Good Code — ISP Applied

```java
interface Workable   { void work(); }
interface Eatable    { void eat();  }
interface Sleepable  { void sleep(); }
interface Driveable  { void drive(); }

class HumanWorker implements Workable, Eatable, Sleepable, Driveable {
    @Override public void work()  { /* human work */ }
    @Override public void eat()   { /* eating */ }
    @Override public void sleep() { /* sleeping */ }
    @Override public void drive() { /* driving */ }
}

class RobotWorker implements Workable {
    @Override public void work() { /* robot work */ }
    // No forced empty implementations!
}
```

---

#### 📖 D — Dependency Inversion Principle (DIP)

> High-level modules should not depend on low-level modules. Both should depend on abstractions.

#### ❌ Bad Code — DIP Violation

```java
class OrderService {
    // Depends directly on concrete MySQLOrderRepository — tightly coupled
    private MySQLOrderRepository repository = new MySQLOrderRepository();

    public void placeOrder(Order order) {
        repository.save(order);  // can't swap to Postgres or mock in tests
    }
}

class MySQLOrderRepository {
    public void save(Order order) { /* MySQL-specific code */ }
}
```

#### ✅ Good Code — DIP Applied

```java
// Abstraction — both layers depend on this
interface OrderRepository {
    void save(Order order);
    Optional<Order> findById(String id);
}

// Low-level — implements the abstraction
class MySQLOrderRepository implements OrderRepository {
    @Override public void save(Order order) { /* MySQL */ }
    @Override public Optional<Order> findById(String id) { /* MySQL */ return Optional.empty(); }
}

class InMemoryOrderRepository implements OrderRepository {
    private final Map<String, Order> store = new HashMap<>();
    @Override public void save(Order order) { store.put(order.id(), order); }
    @Override public Optional<Order> findById(String id) { return Optional.ofNullable(store.get(id)); }
}

// High-level — depends on abstraction, NOT concrete implementation
class OrderService {
    private final OrderRepository repository;  // injected, not new'd

    // Constructor injection (preferred)
    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }

    public void placeOrder(Order order) {
        repository.save(order);  // works with MySQL, Postgres, InMemory, or any mock
    }
}
```

---

### 10.2 DRY, KISS, YAGNI

#### 📖 DRY — Don't Repeat Yourself

> Every piece of knowledge must have a single, unambiguous, authoritative representation in the system.

```java
// VIOLATION — validation logic duplicated in 3 places
class UserController {
    public void register(String email) {
        if (email == null || !email.contains("@")) throw new RuntimeException("Invalid email");
        // ...
    }
    public void updateEmail(String email) {
        if (email == null || !email.contains("@")) throw new RuntimeException("Invalid email");
        // ...
    }
    public void resetPassword(String email) {
        if (email == null || !email.contains("@")) throw new RuntimeException("Invalid email");
        // ...
    }
}

// FIX — extract once
class EmailValidator {
    public static void validate(String email) {
        if (email == null || !email.contains("@"))
            throw new IllegalArgumentException("Invalid email: " + email);
    }
}
```

#### 📖 KISS — Keep It Simple, Stupid

> Simplicity is a goal. The simpler the code, the less that can go wrong.

```java
// Overcomplicated — introduces abstraction for a one-liner
class NumberDoubler {
    interface DoublingStrategy { int execute(int n); }
    class MultiplicationDoubler implements DoublingStrategy {
        @Override public int execute(int n) { return n * 2; }
    }
    public int doubleNumber(int n, DoublingStrategy strategy) { return strategy.execute(n); }
}

// KISS — the right amount of abstraction for the problem
int doubled = n * 2;
```

#### 📖 YAGNI — You Ain't Gonna Need It

> Don't implement functionality until you actually need it.

```java
// VIOLATION — building "extensibility" that never gets used
abstract class AbstractDataProcessorFactoryBuilderStrategy { ... }
interface DataProcessorFactory { ... }
class DataProcessorFactoryImpl extends AbstractDataProcessorFactoryBuilderStrategy
    implements DataProcessorFactory { ... }

// When all you needed was:
class CsvParser {
    List<String[]> parse(String csv) { ... }
}
```

---

### 10.3 Composition Over Inheritance

#### 📖 Why Inheritance Is Overused

Inheritance creates a tight coupling between parent and child. Changing the parent can break all subclasses. Deep hierarchies become fragile, and the **fragile base class problem** is well-documented.

**Prefer composition** (HAS-A) unless the relationship is genuinely IS-A AND the subtype is substitutable (passes LSP).

#### ❌ Bad Code — Inappropriate Inheritance

```java
// Stack should NOT extend Vector — Stack IS-NOT-A Vector
// java.util.Stack extends Vector — this is the historic mistake in the JDK
// Result: Stack exposes remove(int index), which violates stack semantics
java.util.Stack<String> stack = new java.util.Stack<>();
stack.push("a");
stack.remove(0);  // direct vector access — breaks stack invariant!
```

#### ✅ Good Code — Composition

```java
// Stack composed from Deque — HAS-A relationship
class Stack<T> {
    private final Deque<T> storage = new ArrayDeque<>();

    public void push(T item) { storage.push(item); }
    public T    pop()        { return storage.pop(); }
    public T    peek()       { return storage.peek(); }
    public boolean isEmpty() { return storage.isEmpty(); }
    public int size()        { return storage.size(); }
    // No expose of remove(int), add(int, T), etc. — stack contract preserved
}
```

#### 🧪 Full Runnable Code — Composition Patterns

```java
import java.util.*;
import java.util.function.*;

public class CompositionDemo {

    // Strategy pattern via composition — behavior is pluggable
    record Logger(String name, Consumer<String> output) {
        public void log(String message) {
            output.accept("[" + name + "] " + message);
        }

        public Logger withPrefix(String prefix) {
            return new Logger(name, msg -> output.accept(prefix + msg));
        }
    }

    // Decorator pattern via composition — wrapping without inheritance
    interface TextProcessor {
        String process(String input);
    }

    record TrimProcessor()   implements TextProcessor {
        public String process(String input) { return input.strip(); }
    }

    record UpperProcessor(TextProcessor delegate) implements TextProcessor {
        public String process(String input) { return delegate.process(input).toUpperCase(); }
    }

    record PrefixProcessor(TextProcessor delegate, String prefix) implements TextProcessor {
        public String process(String input) { return prefix + delegate.process(input); }
    }

    // Mixin-like composition via interfaces with default methods
    interface Auditable {
        default void audit(String action) {
            System.out.println("[AUDIT] " + getClass().getSimpleName() + " → " + action);
        }
    }

    interface Cacheable {
        Map<String, Object> getCache();
        default <T> Optional<T> fromCache(String key, Class<T> type) {
            return Optional.ofNullable(type.cast(getCache().get(key)));
        }
        default void cache(String key, Object value) {
            getCache().put(key, value);
        }
    }

    static class UserService implements Auditable, Cacheable {
        private final Map<String, Object> cache = new HashMap<>();
        @Override public Map<String, Object> getCache() { return cache; }

        public String getUser(String id) {
            return fromCache(id, String.class).orElseGet(() -> {
                audit("cache miss for " + id);
                String user = "User-" + id;  // DB lookup
                cache(id, user);
                return user;
            });
        }
    }

    public static void main(String[] args) {
        // Logger composition
        Logger base    = new Logger("App", System.out::println);
        Logger prefixed = base.withPrefix(">>> ");
        base.log("Starting up");
        prefixed.log("Request received");

        // Processor chain via composition (no inheritance!)
        TextProcessor pipeline = new PrefixProcessor(
            new UpperProcessor(new TrimProcessor()),
            ">>> "
        );
        System.out.println(pipeline.process("  hello world  "));  // >>> HELLO WORLD

        // Mixin via interfaces
        UserService svc = new UserService();
        System.out.println(svc.getUser("123"));  // cache miss, then stored
        System.out.println(svc.getUser("123"));  // from cache
    }
}
```

---

### 10.4 Dependency Injection (DI)

#### 📖 Three Types of Injection

```java
interface NotificationService { void send(String msg); }
class EmailService implements NotificationService { public void send(String msg) { System.out.println("Email: " + msg); } }
class SmsService   implements NotificationService { public void send(String msg) { System.out.println("SMS: " + msg);   } }

// TYPE 1: Constructor Injection (preferred)
// — dependencies explicit, class always in valid state, easy to test
class OrderProcessor {
    private final NotificationService notifier;
    private final OrderRepository     repo;

    public OrderProcessor(NotificationService notifier, OrderRepository repo) {
        this.notifier = Objects.requireNonNull(notifier, "notifier is required");
        this.repo     = Objects.requireNonNull(repo,     "repo is required");
    }

    public void process(Order order) {
        repo.save(order);
        notifier.send("Order " + order.id() + " processed");
    }
}

// TYPE 2: Setter Injection (for optional dependencies)
class ReportService {
    private NotificationService notifier = msg -> {};  // no-op default

    public void setNotifier(NotificationService notifier) {
        this.notifier = Objects.requireNonNull(notifier);
    }
}

// TYPE 3: Interface Injection (rare in Java — framework-driven)
interface NotificationAware {
    void inject(NotificationService service);
}
```

#### 📖 Manual DI Container (Simplified)

```java
import java.util.*;
import java.util.function.*;

// Minimal DI container to illustrate the concept
class Container {
    private final Map<Class<?>, Supplier<?>> registry = new HashMap<>();

    public <T> void register(Class<T> type, Supplier<T> factory) {
        registry.put(type, factory);
    }

    @SuppressWarnings("unchecked")
    public <T> T get(Class<T> type) {
        Supplier<?> factory = registry.get(type);
        if (factory == null) throw new RuntimeException("No binding for " + type.getSimpleName());
        return (T) factory.get();
    }
}

// Usage
Container container = new Container();
container.register(OrderRepository.class,     InMemoryOrderRepository::new);
container.register(NotificationService.class, EmailService::new);
container.register(OrderProcessor.class,      () ->
    new OrderProcessor(
        container.get(NotificationService.class),
        container.get(OrderRepository.class)
    )
);

OrderProcessor processor = container.get(OrderProcessor.class);
```

---

### 10.5 Immutability in OOP

#### 📖 Rules for True Immutability

1. All fields `private final`
2. No setters
3. Class `final` (or use sealed to prevent mutable subclasses)
4. Defensive copies of mutable fields in constructor and getters
5. If returning mutable field, return a copy

```java
import java.util.*;
import java.time.*;

// Truly immutable class
public final class ImmutableOrder {

    private final String         id;
    private final String         customerId;
    private final List<String>   items;          // List is mutable — must copy
    private final Instant        createdAt;

    public ImmutableOrder(String id, String customerId, List<String> items) {
        this.id         = Objects.requireNonNull(id);
        this.customerId = Objects.requireNonNull(customerId);
        this.items      = List.copyOf(items);    // defensive copy → immutable
        this.createdAt  = Instant.now();         // Instant is already immutable
    }

    public String       id()         { return id; }
    public String       customerId() { return customerId; }
    public List<String> items()      { return items; }  // safe: List.copyOf is unmodifiable
    public Instant      createdAt()  { return createdAt; }

    // "Wither" pattern — return new instance with changed field
    public ImmutableOrder withCustomer(String newCustomerId) {
        return new ImmutableOrder(id, newCustomerId, items);
    }

    @Override public String toString() {
        return "Order[id=%s, customer=%s, items=%s]".formatted(id, customerId, items);
    }
}
```

---

### 10.6 Common Mistakes — Design Principles

| Principle | Mistake | Fix |
|-----------|---------|-----|
| SRP | God class (everything in one class) | Extract responsibilities into separate classes |
| OCP | Switch/if-else on type tags | Strategy pattern or polymorphism |
| LSP | Throwing `UnsupportedOperationException` in subclass | Favor composition; refactor hierarchy |
| ISP | One interface for all operations | Split into role-specific interfaces |
| DIP | `new ConcreteImpl()` inside business logic | Constructor injection + abstractions |
| DRY | Copy-paste code | Extract shared logic to a method/class |
| KISS | Over-engineering for "future requirements" | Solve the problem at hand |
| YAGNI | Generic frameworks for a two-case scenario | Start simple, refactor when needed |
| Composition | Deep inheritance (A→B→C→D→E) | Flatten with composition and interfaces |
| Immutability | Public mutable fields | `private final` + defensive copies |

---

### 10.7 Best Practices — Design Principles

1. **Apply SRP first** — the others become easier when classes have clear, focused purposes.
2. **Inject all dependencies** — if you write `new SomeService()` inside business logic, you've coupled it.
3. **Code to interfaces** — declare fields as `List`, `Map`, `Repository`, never as `ArrayList`, `HashMap`, `MySQLRepository`.
4. **Prefer composition to inheritance** for behavioral reuse; reserve inheritance for true IS-A relationships.
5. **Immutable by default** — design objects to be immutable unless mutation is explicitly required.
6. **Small interfaces over large ones** — a service with 15 methods is probably 3 services.
7. **The SOLID violation finder** — if your unit test requires mocking 5 things, the class violates SRP or DIP.
8. **Avoid inheritance beyond 2 levels** — deep hierarchies are almost always a composition problem.
9. **Use the Wither pattern** (return new instance with changed field) for immutable objects instead of setters.
10. **DRY applies to knowledge, not code** — identical-looking code for different concepts should stay separate.

---

### 10.8 Interview Q&A — Design Principles

**Q: What is the Open/Closed Principle and how do you apply it in Java?**  
A: OCP states that code should be open for extension but closed for modification. In Java, achieve this by using interfaces and abstract classes: define the contract once, then extend behavior by adding new implementations. The strategy pattern (pluggable algorithms via interface) and the template method pattern are the two most common OOP realizations.

**Q: What is the Liskov Substitution Principle and what is the classic violation?**  
A: LSP states that subtypes must be substitutable for their base types without breaking program correctness. The classic violation is `Square extends Rectangle` — setting width also sets height in Square, so code that sets width and height independently on a Rectangle produces wrong results with a Square. Fix: use sealed types or common interface, not inheritance.

**Q: What is the difference between Dependency Injection and Dependency Inversion?**  
A: DIP is a design principle (depend on abstractions, not concretions). DI is a technique for achieving DIP: instead of a class creating its dependencies, they are provided externally (injected). Spring, Guice, and CDI are DI frameworks. You can apply DIP without a framework by manually passing dependencies through constructors.

**Q: Why is composition preferred over inheritance for code reuse?**  
A: Inheritance creates tight coupling — child classes depend on parent implementation details (fragile base class problem). Composition is looser: a class holds a reference to another, with no implicit dependency on its internals. Composed behavior is also more flexible at runtime (strategy pattern), while inheritance hierarchies are fixed at compile time.

**Q: What is the fragile base class problem?**  
A: When a base class changes its implementation, subclasses that rely on the old behavior break — even though the public API didn't change. This is why Effective Java (Bloch) recommends designing for inheritance explicitly (`@Override` notes, `final` methods) or prohibiting it (`final class`).

---

## PART 11 – DESIGN PATTERNS

> **Covers:** 5 Creational, 5 Structural, 6 Behavioral — all with full Java OOP implementation and Java 8+ idiomatic versions

---

### 11.1 Creational Patterns

#### 📖 Singleton

Ensures only one instance of a class exists. Use for: shared configuration, thread pool, connection pool, logging.

```java
// Thread-safe, lazy-init Singleton (Bill Pugh / initialization-on-demand holder)
public final class AppConfig {
    private final String dbUrl;
    private final int    maxConnections;

    private AppConfig() {
        // Load from environment / properties
        this.dbUrl          = System.getenv().getOrDefault("DB_URL", "jdbc:h2:mem:test");
        this.maxConnections  = Integer.parseInt(System.getenv().getOrDefault("DB_POOL", "10"));
    }

    // Inner class is loaded lazily (only when getInstance() is first called)
    // Class loading is thread-safe in the JVM — no synchronization needed
    private static final class Holder {
        static final AppConfig INSTANCE = new AppConfig();
    }

    public static AppConfig getInstance() { return Holder.INSTANCE; }

    public String dbUrl()         { return dbUrl; }
    public int    maxConnections() { return maxConnections; }
}

// Enum Singleton — serialization-safe, reflection-safe (Bloch's recommendation)
public enum DatabaseConnection {
    INSTANCE;
    private final String url = "jdbc:h2:mem:test";
    public String getUrl() { return url; }
    public void executeQuery(String sql) { System.out.println("Executing: " + sql); }
}
```

---

#### 📖 Factory Method

Defines an interface for creating an object, letting subclasses decide which class to instantiate.

```java
// Product hierarchy
interface Notification {
    void send(String message, String recipient);
}

class EmailNotification implements Notification {
    public void send(String message, String to) {
        System.out.printf("EMAIL to %s: %s%n", to, message);
    }
}

class SmsNotification implements Notification {
    public void send(String message, String to) {
        System.out.printf("SMS to %s: %s%n", to, message);
    }
}

class PushNotification implements Notification {
    public void send(String message, String to) {
        System.out.printf("PUSH to device %s: %s%n", to, message);
    }
}

// Factory — Java 8+ with enum + method reference
enum NotificationChannel {
    EMAIL(EmailNotification::new),
    SMS(SmsNotification::new),
    PUSH(PushNotification::new);

    private final java.util.function.Supplier<Notification> factory;
    NotificationChannel(java.util.function.Supplier<Notification> factory) {
        this.factory = factory;
    }
    public Notification create() { return factory.get(); }
}

// Usage
Notification n = NotificationChannel.EMAIL.create();
n.send("Your order shipped!", "alice@example.com");
```

---

#### 📖 Abstract Factory

Creates families of related objects without specifying concrete classes.

```java
// UI Factory — produces consistent widget families
interface Button  { void render(); void onClick(); }
interface TextBox { void render(); String getText(); }

// Light theme
class LightButton  implements Button  {
    public void render()   { System.out.println("[Light Button]"); }
    public void onClick()  { System.out.println("Light button clicked"); }
}
class LightTextBox implements TextBox {
    public void render()        { System.out.println("[Light TextBox]"); }
    public String getText()     { return "light input"; }
}

// Dark theme
class DarkButton  implements Button  {
    public void render()   { System.out.println("[Dark Button]"); }
    public void onClick()  { System.out.println("Dark button clicked"); }
}
class DarkTextBox implements TextBox {
    public void render()        { System.out.println("[Dark TextBox]"); }
    public String getText()     { return "dark input"; }
}

// Abstract Factory
interface UIFactory {
    Button  createButton();
    TextBox createTextBox();

    static UIFactory forTheme(String theme) {
        return switch (theme) {
            case "dark"  -> new DarkUIFactory();
            case "light" -> new LightUIFactory();
            default      -> throw new IllegalArgumentException("Unknown theme: " + theme);
        };
    }
}

class LightUIFactory implements UIFactory {
    public Button  createButton()  { return new LightButton(); }
    public TextBox createTextBox() { return new LightTextBox(); }
}

class DarkUIFactory implements UIFactory {
    public Button  createButton()  { return new DarkButton(); }
    public TextBox createTextBox() { return new DarkTextBox(); }
}

// Application — uses factory, never concrete types
class Application {
    private final Button  btn;
    private final TextBox txt;

    Application(UIFactory factory) {
        this.btn = factory.createButton();
        this.txt = factory.createTextBox();
    }

    void render() { btn.render(); txt.render(); }
}
```

---

#### 📖 Builder

Constructs a complex object step by step. Use when a constructor has many optional parameters.

```java
// Immutable object built by a fluent Builder
public final class HttpRequest {
    private final String method;
    private final String url;
    private final Map<String, String> headers;
    private final String body;
    private final int    timeoutMs;

    private HttpRequest(Builder b) {
        this.method    = b.method;
        this.url       = b.url;
        this.headers   = Map.copyOf(b.headers);
        this.body      = b.body;
        this.timeoutMs = b.timeoutMs;
    }

    public String              method()    { return method;    }
    public String              url()       { return url;       }
    public Map<String, String> headers()   { return headers;   }
    public String              body()      { return body;      }
    public int                 timeoutMs() { return timeoutMs; }

    public static Builder builder(String method, String url) { return new Builder(method, url); }

    public static final class Builder {
        private final String method;
        private final String url;
        private final Map<String, String> headers = new LinkedHashMap<>();
        private String body       = null;
        private int    timeoutMs  = 5000;

        private Builder(String method, String url) {
            this.method = Objects.requireNonNull(method);
            this.url    = Objects.requireNonNull(url);
        }

        public Builder header(String name, String value) {
            headers.put(name, value); return this;
        }
        public Builder body(String body)         { this.body      = body;      return this; }
        public Builder timeout(int ms)           { this.timeoutMs = ms;        return this; }
        public Builder bearerToken(String token) { return header("Authorization", "Bearer " + token); }
        public Builder json()                    { return header("Content-Type", "application/json"); }

        public HttpRequest build() {
            if (body != null && method.equals("GET"))
                throw new IllegalStateException("GET requests cannot have a body");
            return new HttpRequest(this);
        }
    }

    @Override public String toString() {
        return "%s %s (timeout=%dms, headers=%s, body=%s)".formatted(method, url, timeoutMs, headers, body);
    }
}

// Usage
HttpRequest request = HttpRequest.builder("POST", "https://api.example.com/orders")
    .bearerToken("my-secret-token")
    .json()
    .body("{\"item\":\"widget\",\"qty\":3}")
    .timeout(10_000)
    .build();
System.out.println(request);
```

---

#### 📖 Prototype

Creates new objects by cloning an existing object. Use when object creation is expensive and new objects are slight variations.

```java
// Deep-clone via copy constructor (preferred over Cloneable)
public class QueryTemplate {
    private final String     baseQuery;
    private final Map<String, String> params;
    private final List<String>        orderBy;

    public QueryTemplate(String baseQuery) {
        this.baseQuery = baseQuery;
        this.params    = new LinkedHashMap<>();
        this.orderBy   = new ArrayList<>();
    }

    // Copy constructor — deep clone
    public QueryTemplate(QueryTemplate original) {
        this.baseQuery = original.baseQuery;
        this.params    = new LinkedHashMap<>(original.params);
        this.orderBy   = new ArrayList<>(original.orderBy);
    }

    public QueryTemplate withParam(String key, String value) {
        QueryTemplate copy = new QueryTemplate(this);
        copy.params.put(key, value);
        return copy;
    }

    public QueryTemplate withOrderBy(String column) {
        QueryTemplate copy = new QueryTemplate(this);
        copy.orderBy.add(column);
        return copy;
    }
}

// Registry of reusable templates
Map<String, QueryTemplate> templates = Map.of(
    "users-by-dept", new QueryTemplate("SELECT * FROM users WHERE dept = :dept"),
    "orders-recent", new QueryTemplate("SELECT * FROM orders WHERE created > :since")
);

// Clone and customize — original unmodified
QueryTemplate myQuery = new QueryTemplate(templates.get("users-by-dept"))
    .withParam("dept", "Engineering")
    .withOrderBy("last_name");
```

---

### 11.2 Structural Patterns

#### 📖 Adapter

Converts the interface of a class into another interface clients expect. Bridges incompatible interfaces.

```java
// Legacy payment system (cannot change)
class LegacyPaymentGateway {
    public String processPayment(int amountCents, String cardNumber) {
        return "LEGACY_TXN_" + amountCents + "_" + cardNumber.substring(cardNumber.length() - 4);
    }
}

// Modern payment interface our code expects
interface PaymentProcessor {
    String charge(double amount, String currency, String cardToken);
}

// Adapter — wraps legacy, implements modern interface
class LegacyPaymentAdapter implements PaymentProcessor {
    private final LegacyPaymentGateway gateway;

    LegacyPaymentAdapter(LegacyPaymentGateway gateway) {
        this.gateway = gateway;
    }

    @Override
    public String charge(double amount, String currency, String cardToken) {
        if (!"USD".equals(currency))
            throw new UnsupportedOperationException("Legacy gateway only supports USD");
        int cents = (int)(amount * 100);
        String legacyResult = gateway.processPayment(cents, cardToken);
        return "adapted:" + legacyResult;
    }
}

// Usage — client code uses the modern interface
PaymentProcessor processor = new LegacyPaymentAdapter(new LegacyPaymentGateway());
String txId = processor.charge(99.99, "USD", "4242424242424242");
System.out.println(txId);
```

---

#### 📖 Decorator

Adds behavior to an object dynamically without subclassing.

```java
// Base interface
interface DataStore {
    void write(String key, String value);
    String read(String key);
}

// Concrete implementation
class InMemoryStore implements DataStore {
    private final Map<String, String> store = new HashMap<>();
    public void   write(String key, String value) { store.put(key, value); }
    public String read(String key)                { return store.get(key); }
}

// Abstract decorator base
abstract class DataStoreDecorator implements DataStore {
    protected final DataStore delegate;
    DataStoreDecorator(DataStore delegate) { this.delegate = delegate; }
    public void   write(String key, String value) { delegate.write(key, value); }
    public String read(String key)                { return delegate.read(key); }
}

// Logging decorator
class LoggingStore extends DataStoreDecorator {
    LoggingStore(DataStore delegate) { super(delegate); }

    @Override public void write(String key, String value) {
        System.out.printf("[LOG] WRITE key=%s%n", key);
        super.write(key, value);
    }
    @Override public String read(String key) {
        String result = super.read(key);
        System.out.printf("[LOG] READ key=%s → %s%n", key, result);
        return result;
    }
}

// Compression decorator (conceptual — illustrates stacking)
class CompressingStore extends DataStoreDecorator {
    CompressingStore(DataStore delegate) { super(delegate); }

    @Override public void write(String key, String value) {
        String compressed = "[GZ]" + value;  // simulate compression
        super.write(key, compressed);
    }
    @Override public String read(String key) {
        String data = super.read(key);
        return data != null ? data.replace("[GZ]", "") : null;  // decompress
    }
}

// Usage — stack decorators
DataStore store = new LoggingStore(new CompressingStore(new InMemoryStore()));
store.write("user:1", "{\"name\":\"Alice\"}");
System.out.println(store.read("user:1"));
// [LOG] WRITE key=user:1
// [LOG] READ key=user:1 → {"name":"Alice"}
```

---

#### 📖 Proxy

Provides a surrogate or placeholder for another object. Useful for: lazy loading, access control, caching, logging.

```java
// Subject interface
interface UserService {
    String getUser(String id);
    void   updateUser(String id, String name);
}

class RealUserService implements UserService {
    public String getUser(String id)              { return "User-" + id;  }
    public void   updateUser(String id, String n) { System.out.println("Updated " + id); }
}

// Caching proxy
class CachingUserServiceProxy implements UserService {
    private final UserService   delegate;
    private final Map<String, String> cache = new HashMap<>();

    CachingUserServiceProxy(UserService delegate) { this.delegate = delegate; }

    @Override public String getUser(String id) {
        return cache.computeIfAbsent(id, key -> {
            System.out.println("Cache miss for " + key);
            return delegate.getUser(key);
        });
    }

    @Override public void updateUser(String id, String name) {
        cache.remove(id);  // invalidate cache on update
        delegate.updateUser(id, name);
    }
}
```

---

#### 📖 Facade

Provides a simplified interface to a complex subsystem.

```java
// Complex subsystems
class OrderValidator  { boolean validate(Order o) { return o != null; } }
class InventoryService { void reserve(Order o) { System.out.println("Inventory reserved"); } }
class PaymentService   { String charge(Order o)  { return "txn-001"; } }
class ShippingService  { String ship(Order o)    { return "tracking-123"; } }
class EmailService     { void confirm(Order o, String txn) { System.out.println("Email sent"); } }

// Facade — one method hides 5 subsystems
class OrderFacade {
    private final OrderValidator   validator   = new OrderValidator();
    private final InventoryService inventory   = new InventoryService();
    private final PaymentService   payment     = new PaymentService();
    private final ShippingService  shipping    = new ShippingService();
    private final EmailService     email       = new EmailService();

    public String placeOrder(Order order) {
        if (!validator.validate(order))
            throw new IllegalArgumentException("Invalid order");
        inventory.reserve(order);
        String txnId    = payment.charge(order);
        String tracking = shipping.ship(order);
        email.confirm(order, txnId);
        return tracking;
    }
}

// Client only needs to know about OrderFacade
String tracking = new OrderFacade().placeOrder(myOrder);
```

---

#### 📖 Composite

Composes objects into tree structures to represent part-whole hierarchies. Treats individual objects and compositions uniformly.

```java
// File system example
interface FileSystemNode {
    String name();
    long size();
    void print(String indent);
}

record File(String name, long size) implements FileSystemNode {
    public void print(String indent) {
        System.out.printf("%s📄 %s (%d bytes)%n", indent, name, size);
    }
}

class Directory implements FileSystemNode {
    private final String name;
    private final List<FileSystemNode> children = new ArrayList<>();

    Directory(String name) { this.name = name; }
    public String name()    { return name; }
    public void add(FileSystemNode node) { children.add(node); }

    public long size() {
        return children.stream().mapToLong(FileSystemNode::size).sum();
    }

    public void print(String indent) {
        System.out.printf("%s📁 %s (%d bytes)%n", indent, name, size());
        children.forEach(c -> c.print(indent + "  "));
    }
}

// Build tree
Directory root = new Directory("root");
Directory src  = new Directory("src");
src.add(new File("Main.java",    1024));
src.add(new File("Utils.java",   512));
Directory test = new Directory("test");
test.add(new File("MainTest.java", 2048));
root.add(src);
root.add(test);
root.add(new File("pom.xml", 4096));
root.print("");
```

---

### 11.3 Behavioral Patterns

#### 📖 Observer

Defines a one-to-many dependency so that when one object changes state, all dependents are notified.

```java
import java.util.*;
import java.util.function.*;

// Generic event bus — Java 8+ style
class EventBus {
    private final Map<Class<?>, List<Consumer<Object>>> listeners = new HashMap<>();

    @SuppressWarnings("unchecked")
    public <T> void subscribe(Class<T> eventType, Consumer<T> handler) {
        listeners.computeIfAbsent(eventType, k -> new ArrayList<>())
                 .add(event -> handler.accept((T) event));
    }

    public void publish(Object event) {
        listeners.getOrDefault(event.getClass(), List.of())
                 .forEach(handler -> handler.accept(event));
    }
}

// Domain events
record OrderPlacedEvent(String orderId, double amount) {}
record OrderShippedEvent(String orderId, String trackingCode) {}

// Usage
EventBus bus = new EventBus();
bus.subscribe(OrderPlacedEvent.class,  e -> System.out.println("[EMAIL] Order placed: "   + e.orderId()));
bus.subscribe(OrderPlacedEvent.class,  e -> System.out.println("[AUDIT] Amount: $"        + e.amount()));
bus.subscribe(OrderShippedEvent.class, e -> System.out.println("[SMS] Tracking: "          + e.trackingCode()));

bus.publish(new OrderPlacedEvent("order-1", 99.99));
bus.publish(new OrderShippedEvent("order-1", "TRK-123456"));
```

---

#### 📖 Strategy

Defines a family of algorithms, encapsulates each one, and makes them interchangeable.

```java
// Sorting strategy example
@FunctionalInterface
interface SortStrategy<T> {
    List<T> sort(List<T> items);
}

class Sorter<T> {
    private SortStrategy<T> strategy;

    public Sorter(SortStrategy<T> strategy) { this.strategy = strategy; }
    public void setStrategy(SortStrategy<T> s) { this.strategy = s; }
    public List<T> sort(List<T> items)      { return strategy.sort(items); }
}

// Strategies as lambdas (since SortStrategy is @FunctionalInterface)
SortStrategy<Integer> ascending  = items -> items.stream().sorted().toList();
SortStrategy<Integer> descending = items -> items.stream().sorted(Comparator.reverseOrder()).toList();
SortStrategy<Integer> shuffled   = items -> { var copy = new ArrayList<>(items); Collections.shuffle(copy); return copy; };

Sorter<Integer> sorter = new Sorter<>(ascending);
System.out.println(sorter.sort(List.of(3,1,4,1,5,9)));  // [1,1,3,4,5,9]
sorter.setStrategy(descending);
System.out.println(sorter.sort(List.of(3,1,4,1,5,9)));  // [9,5,4,3,1,1]
```

---

#### 📖 Command

Encapsulates a request as an object, allowing undo, redo, queuing, and logging.

```java
@FunctionalInterface
interface Command {
    void execute();
    default Command andThen(Command next) { return () -> { execute(); next.execute(); }; }
}

// Undoable command
interface UndoableCommand extends Command {
    void undo();
}

// Text editor with history
class TextEditor {
    private final StringBuilder text = new StringBuilder();
    private final Deque<UndoableCommand> history = new ArrayDeque<>();

    public void executeCommand(UndoableCommand cmd) {
        cmd.execute();
        history.push(cmd);
    }

    public void undo() {
        if (!history.isEmpty()) history.pop().undo();
    }

    public UndoableCommand insertCommand(int pos, String str) {
        return new UndoableCommand() {
            public void execute() { text.insert(pos, str); }
            public void undo()    { text.delete(pos, pos + str.length()); }
        };
    }

    public String getText() { return text.toString(); }
}

// Usage
TextEditor editor = new TextEditor();
editor.executeCommand(editor.insertCommand(0, "Hello"));
editor.executeCommand(editor.insertCommand(5, " World"));
System.out.println(editor.getText());  // Hello World
editor.undo();
System.out.println(editor.getText());  // Hello
editor.undo();
System.out.println(editor.getText());  // ""
```

---

#### 📖 Template Method

Defines the skeleton of an algorithm, deferring some steps to subclasses.

```java
abstract class DataExporter {
    // Template method — fixed algorithm skeleton
    public final void export(List<?> data, String destination) {
        validateData(data);
        String formatted = format(data);
        write(formatted, destination);
        notifyComplete(destination);
    }

    protected void validateData(List<?> data) {
        if (data == null || data.isEmpty())
            throw new IllegalArgumentException("No data to export");
    }

    protected abstract String format(List<?> data);
    protected abstract void   write(String content, String destination);

    protected void notifyComplete(String dest) {
        System.out.println("Export complete: " + dest);
    }
}

class CsvExporter extends DataExporter {
    @Override protected String format(List<?> data) {
        return data.stream().map(Object::toString).collect(java.util.stream.Collectors.joining(","));
    }
    @Override protected void write(String content, String dest) {
        System.out.printf("Writing CSV to %s: %s%n", dest, content);
    }
}

class JsonExporter extends DataExporter {
    @Override protected String format(List<?> data) {
        return "[" + data.stream().map(o -> "\"" + o + "\"")
                         .collect(java.util.stream.Collectors.joining(",")) + "]";
    }
    @Override protected void write(String content, String dest) {
        System.out.printf("Writing JSON to %s: %s%n", dest, content);
    }
}
```

---

#### 📖 Chain of Responsibility

Passes a request along a chain of handlers, each deciding to process or pass on.

```java
@FunctionalInterface
interface RequestHandler {
    boolean handle(HttpRequest request);

    default RequestHandler then(RequestHandler next) {
        return req -> this.handle(req) || next.handle(req);
    }
}

// Build pipeline via composition
RequestHandler authHandler = req -> {
    if (req.headers().containsKey("Authorization")) return false;  // pass through
    System.out.println("AUTH FAILED: " + req.url());
    return true;  // handled (rejected)
};

RequestHandler rateLimiter = req -> {
    System.out.println("Rate check passed for: " + req.url());
    return false;  // pass through
};

RequestHandler businessLogic = req -> {
    System.out.println("Processing: " + req.url());
    return true;  // handled
};

RequestHandler pipeline = authHandler.then(rateLimiter).then(businessLogic);

// Simulate requests
var authorizedReq   = HttpRequest.builder("GET", "/api/users").header("Authorization", "Bearer token").build();
var unauthorizedReq = HttpRequest.builder("GET", "/api/users").build();

pipeline.handle(authorizedReq);
pipeline.handle(unauthorizedReq);
```

---

#### 📖 State

Allows an object to alter its behavior when its internal state changes. The object will appear to change its class.

```java
// Traffic light state machine
sealed interface LightState permits LightState.Red, LightState.Yellow, LightState.Green {}

record Red()    implements LightState {}
record Yellow() implements LightState {}
record Green()  implements LightState {}

class TrafficLight {
    private LightState state = new Red();

    public String display() {
        return switch (state) {
            case Red()    -> "🔴 STOP";
            case Yellow() -> "🟡 CAUTION";
            case Green()  -> "🟢 GO";
        };
    }

    public void next() {
        state = switch (state) {
            case Red()    -> new Green();
            case Green()  -> new Yellow();
            case Yellow() -> new Red();
        };
    }
}

// Usage
TrafficLight light = new TrafficLight();
for (int i = 0; i < 6; i++) {
    System.out.println(light.display());
    light.next();
}
```

---

### 11.4 Pattern Selection Guide

| Problem | Pattern |
|---------|---------|
| Single instance needed | Singleton (enum-based) |
| Object creation is complex | Builder |
| Many similar object variants | Prototype + copy constructor |
| Decouple object creation | Factory Method / Abstract Factory |
| Incompatible interfaces | Adapter |
| Add behavior without subclassing | Decorator |
| Simplify complex subsystem API | Facade |
| Control access, caching, lazy load | Proxy |
| Part-whole tree hierarchy | Composite |
| Pluggable algorithms | Strategy |
| Notify many objects of events | Observer |
| Undo/redo, queuing requests | Command |
| Algorithm skeleton with variable steps | Template Method |
| Multiple handlers for a request | Chain of Responsibility |
| Object behavior depends on state | State |

---

### 11.5 Interview Q&A — Design Patterns

**Q: What is the difference between Factory Method and Abstract Factory?**  
A: Factory Method uses one method to create one type of product — subclasses decide the concrete type. Abstract Factory provides an interface to create a family of related products (e.g., Button + TextBox + Scrollbar for Light vs Dark theme) — the entire factory is swapped to change the product family.

**Q: How does Decorator differ from Proxy?**  
A: Both wrap an object and implement the same interface. Decorator adds new behavior/responsibilities (logging, compression, encryption). Proxy controls access or provides a substitute (caching, lazy loading, access control). Decorator is about enhancement; Proxy is about access management.

**Q: Why is the Singleton enum approach preferred over double-checked locking?**  
A: Enum Singleton is: thread-safe by default (JVM guarantees class loading is atomic), serialization-safe (Enum deserialization never creates new instances), and reflection-safe (cannot use `Constructor.newInstance()` on enum). Double-checked locking with `volatile` works but is subtle and easy to get wrong.

**Q: When would you use Strategy vs Template Method?**  
A: Both define variable algorithms. Strategy uses composition — behavior is injected (interface/lambda). Template Method uses inheritance — the skeleton is in the base class, variable steps in subclasses. Prefer Strategy for flexibility and testability; use Template Method when the algorithm skeleton must be fixed and shared across subclasses.

**Q: What is the Observer pattern and how does Java implement it?**  
A: Observer (also called Pub/Sub or Event-Driven) defines a 1:N relationship where a subject notifies all registered observers on state change. Java provides: `java.util.Observable` (deprecated Java 9+), `java.beans.PropertyChangeSupport`, and frameworks like Spring's `ApplicationEventPublisher`. In modern Java 8+, an `EventBus` with `Consumer<T>` subscribers is cleaner than `Observable`.

---

## PART 12 – REAL-WORLD SYSTEM DESIGN IN OOP

> **Covers:** Library Management System, Banking System, UML Class Diagrams, Refactoring Bad OOP, Anti-Patterns

---

### 12.1 Designing a Library Management System

#### 📖 Requirements

- Books can be borrowed and returned
- Members have borrow limits
- Fines for overdue returns
- Search by title, author, ISBN
- Admin can add/remove books

#### 🧪 Full OOP Design

```java
import java.time.*;
import java.util.*;
import java.util.stream.*;

public class LibrarySystem {

    // ── Domain Model ──────────────────────────────────────────────────────────

    record ISBN(String value) {
        public ISBN {
            if (!value.matches("\\d{13}")) throw new IllegalArgumentException("Invalid ISBN: " + value);
        }
    }

    record Book(ISBN isbn, String title, String author, String genre) {}

    enum MembershipTier { BASIC, PREMIUM, STAFF }

    record Member(String id, String name, MembershipTier tier) {
        public int maxBorrows() {
            return switch (tier) {
                case BASIC   -> 3;
                case PREMIUM -> 7;
                case STAFF   -> 15;
            };
        }
        public int borrowDays() {
            return switch (tier) {
                case BASIC   -> 14;
                case PREMIUM -> 28;
                case STAFF   -> 60;
            };
        }
    }

    record BorrowRecord(String id, Book book, Member member, LocalDate borrowedOn) {
        public LocalDate dueDate() { return borrowedOn.plusDays(member.borrowDays()); }
        public boolean isOverdue() { return LocalDate.now().isAfter(dueDate()); }
        public long    daysOverdue() {
            return isOverdue() ? ChronoUnit.DAYS.between(dueDate(), LocalDate.now()) : 0;
        }
        public double  fine() { return daysOverdue() * 0.50; }  // $0.50/day
    }

    // ── Exceptions ────────────────────────────────────────────────────────────

    static class BookNotFoundException     extends RuntimeException {
        BookNotFoundException(ISBN isbn) { super("Book not found: " + isbn.value()); }
    }
    static class BookNotAvailableException extends RuntimeException {
        BookNotAvailableException(ISBN isbn) { super("Book not available: " + isbn.value()); }
    }
    static class BorrowLimitException      extends RuntimeException {
        BorrowLimitException(Member m) {
            super("Member %s reached borrow limit of %d".formatted(m.name(), m.maxBorrows()));
        }
    }

    // ── Repository ────────────────────────────────────────────────────────────

    interface BookRepository {
        void   add(Book book);
        void   remove(ISBN isbn);
        Optional<Book> findByIsbn(ISBN isbn);
        List<Book> search(String query);
        boolean isAvailable(ISBN isbn);
    }

    static class InMemoryBookRepository implements BookRepository {
        private final Map<ISBN, Book>   books     = new HashMap<>();
        private final Set<ISBN>         borrowed  = new HashSet<>();

        public void add(Book book)     { books.put(book.isbn(), book); }
        public void remove(ISBN isbn)  { books.remove(isbn); }
        public Optional<Book> findByIsbn(ISBN isbn) { return Optional.ofNullable(books.get(isbn)); }
        public boolean isAvailable(ISBN isbn) { return books.containsKey(isbn) && !borrowed.contains(isbn); }
        void markBorrowed(ISBN isbn)   { borrowed.add(isbn); }
        void markReturned(ISBN isbn)   { borrowed.remove(isbn); }

        public List<Book> search(String query) {
            String lower = query.toLowerCase();
            return books.values().stream()
                .filter(b -> b.title().toLowerCase().contains(lower)
                          || b.author().toLowerCase().contains(lower)
                          || b.isbn().value().contains(lower))
                .toList();
        }
    }

    // ── Library Service ───────────────────────────────────────────────────────

    static class LibraryService {
        private final InMemoryBookRepository bookRepo;
        private final Map<String, List<BorrowRecord>> memberRecords = new HashMap<>();
        private int recordCounter = 0;

        LibraryService(InMemoryBookRepository bookRepo) { this.bookRepo = bookRepo; }

        public BorrowRecord borrowBook(Member member, ISBN isbn) {
            Book book = bookRepo.findByIsbn(isbn).orElseThrow(() -> new BookNotFoundException(isbn));
            if (!bookRepo.isAvailable(isbn)) throw new BookNotAvailableException(isbn);

            List<BorrowRecord> active = getActiveRecords(member);
            if (active.size() >= member.maxBorrows()) throw new BorrowLimitException(member);

            BorrowRecord record = new BorrowRecord(
                "BR-" + (++recordCounter), book, member, LocalDate.now());
            memberRecords.computeIfAbsent(member.id(), k -> new ArrayList<>()).add(record);
            bookRepo.markBorrowed(isbn);
            return record;
        }

        public double returnBook(Member member, String recordId) {
            List<BorrowRecord> records = memberRecords.getOrDefault(member.id(), List.of());
            BorrowRecord record = records.stream()
                .filter(r -> r.id().equals(recordId))
                .findFirst()
                .orElseThrow(() -> new RuntimeException("Record not found: " + recordId));

            double fine = record.fine();
            records.remove(record);
            bookRepo.markReturned(record.book().isbn());

            if (fine > 0)
                System.out.printf("Fine for %s: $%.2f%n", member.name(), fine);
            return fine;
        }

        private List<BorrowRecord> getActiveRecords(Member member) {
            return memberRecords.getOrDefault(member.id(), List.of());
        }

        public void printMemberStatus(Member member) {
            List<BorrowRecord> records = getActiveRecords(member);
            System.out.printf("=== %s (%s) === [%d/%d books]%n",
                member.name(), member.tier(), records.size(), member.maxBorrows());
            records.forEach(r -> System.out.printf(
                "  %s: \"%s\" due %s%s%n",
                r.id(), r.book().title(), r.dueDate(),
                r.isOverdue() ? " ⚠ OVERDUE" : ""));
        }
    }

    // ── Main Demo ─────────────────────────────────────────────────────────────

    public static void main(String[] args) {
        var repo    = new InMemoryBookRepository();
        var library = new LibraryService(repo);

        // Add books
        repo.add(new Book(new ISBN("9780134685991"), "Effective Java",        "Joshua Bloch",   "Programming"));
        repo.add(new Book(new ISBN("9780201633610"), "Design Patterns",       "Gang of Four",   "Programming"));
        repo.add(new Book(new ISBN("9780132350884"), "Clean Code",            "Robert Martin",  "Programming"));
        repo.add(new Book(new ISBN("9780596007126"), "Head First Design Pat", "Freeman & Robson","Programming"));

        // Members
        var alice = new Member("M001", "Alice", MembershipTier.PREMIUM);
        var bob   = new Member("M002", "Bob",   MembershipTier.BASIC);

        // Borrow
        var r1 = library.borrowBook(alice, new ISBN("9780134685991"));
        var r2 = library.borrowBook(alice, new ISBN("9780201633610"));
        var r3 = library.borrowBook(bob,   new ISBN("9780132350884"));

        library.printMemberStatus(alice);
        library.printMemberStatus(bob);

        // Search
        System.out.println("\nSearch 'design':");
        repo.search("design").forEach(b -> System.out.println("  " + b.title()));

        // Return
        library.returnBook(alice, r1.id());
        System.out.println("\nAfter return:");
        library.printMemberStatus(alice);

        // Error handling
        try {
            library.borrowBook(bob, new ISBN("9780134685991"));  // already borrowed
        } catch (BookNotAvailableException e) {
            System.out.println("Expected error: " + e.getMessage());
        }
    }
}
```

---

### 12.2 Designing a Banking System

#### 🧪 Full OOP Design

```java
import java.math.BigDecimal;
import java.time.*;
import java.util.*;
import java.util.concurrent.atomic.*;

public class BankingSystem {

    // ── Money (Value Object) ──────────────────────────────────────────────────

    record Money(BigDecimal amount, String currency) {
        public Money {
            if (amount == null)             throw new IllegalArgumentException("Amount required");
            if (amount.compareTo(BigDecimal.ZERO) < 0) throw new IllegalArgumentException("Negative amount");
            if (currency == null || currency.length() != 3) throw new IllegalArgumentException("Invalid currency");
        }

        static Money of(double amount, String currency) {
            return new Money(BigDecimal.valueOf(amount), currency);
        }

        Money add(Money other)     {
            assertCurrency(other);
            return new Money(amount.add(other.amount), currency);
        }

        Money subtract(Money other) {
            assertCurrency(other);
            if (amount.compareTo(other.amount) < 0) throw new InsufficientFundsException(this, other);
            return new Money(amount.subtract(other.amount), currency);
        }

        boolean isGreaterThanOrEqual(Money other) {
            assertCurrency(other);
            return amount.compareTo(other.amount) >= 0;
        }

        private void assertCurrency(Money other) {
            if (!currency.equals(other.currency))
                throw new IllegalArgumentException("Currency mismatch: " + currency + " vs " + other.currency);
        }

        @Override public String toString() {
            return String.format("%s %.2f", currency, amount);
        }
    }

    // ── Exceptions ────────────────────────────────────────────────────────────

    static class InsufficientFundsException extends RuntimeException {
        InsufficientFundsException(Money balance, Money requested) {
            super("Insufficient funds: balance=%s, requested=%s".formatted(balance, requested));
        }
    }

    static class AccountFrozenException extends RuntimeException {
        AccountFrozenException(String accountId) {
            super("Account is frozen: " + accountId);
        }
    }

    // ── Transaction ───────────────────────────────────────────────────────────

    enum TransactionType { DEPOSIT, WITHDRAWAL, TRANSFER_OUT, TRANSFER_IN, FEE }

    record Transaction(String id, TransactionType type, Money amount,
                       String description, Instant timestamp) {}

    // ── Account ───────────────────────────────────────────────────────────────

    sealed interface Account permits Account.CheckingAccount, Account.SavingsAccount {}

    static class CheckingAccount implements Account {
        private final String accountId;
        private final String ownerId;
        private Money balance;
        private boolean frozen = false;
        private final List<Transaction> history = new ArrayList<>();
        private static final AtomicInteger txnCounter = new AtomicInteger(0);

        CheckingAccount(String accountId, String ownerId, Money initialBalance) {
            this.accountId = accountId;
            this.ownerId   = ownerId;
            this.balance   = initialBalance;
        }

        public String accountId()             { return accountId; }
        public Money  balance()               { return balance;   }
        public List<Transaction> history()    { return Collections.unmodifiableList(history); }
        public boolean isFrozen()             { return frozen;    }
        public void    freeze()               { frozen = true;    }
        public void    unfreeze()             { frozen = false;   }

        public Transaction deposit(Money amount, String desc) {
            checkNotFrozen();
            balance = balance.add(amount);
            return record(TransactionType.DEPOSIT, amount, desc);
        }

        public Transaction withdraw(Money amount, String desc) {
            checkNotFrozen();
            balance = balance.subtract(amount);
            return record(TransactionType.WITHDRAWAL, amount, desc);
        }

        Transaction credit(Money amount, String desc) {
            balance = balance.add(amount);
            return record(TransactionType.TRANSFER_IN, amount, desc);
        }

        Transaction debit(Money amount, String desc) {
            checkNotFrozen();
            balance = balance.subtract(amount);
            return record(TransactionType.TRANSFER_OUT, amount, desc);
        }

        private void checkNotFrozen() {
            if (frozen) throw new AccountFrozenException(accountId);
        }

        private Transaction record(TransactionType type, Money amount, String desc) {
            Transaction txn = new Transaction(
                "TXN-" + txnCounter.incrementAndGet(),
                type, amount, desc, Instant.now());
            history.add(txn);
            return txn;
        }
    }

    static class SavingsAccount implements Account {
        private final String ownerId;
        private final String accountId;
        private Money balance;
        private final BigDecimal interestRate;   // annual, e.g. 0.025 = 2.5%
        private final List<Transaction> history = new ArrayList<>();

        SavingsAccount(String accountId, String ownerId, Money initialBalance, BigDecimal interestRate) {
            this.accountId    = accountId;
            this.ownerId      = ownerId;
            this.balance      = initialBalance;
            this.interestRate = interestRate;
        }

        public String accountId() { return accountId; }
        public Money  balance()   { return balance;   }

        public Money applyMonthlyInterest() {
            BigDecimal monthlyRate    = interestRate.divide(BigDecimal.valueOf(12), 10, java.math.RoundingMode.HALF_UP);
            BigDecimal interestAmount = balance.amount().multiply(monthlyRate)
                                               .setScale(2, java.math.RoundingMode.HALF_UP);
            Money interest = new Money(interestAmount, balance.currency());
            balance = balance.add(interest);
            history.add(new Transaction("INT-" + System.nanoTime(),
                TransactionType.DEPOSIT, interest, "Monthly interest", Instant.now()));
            return interest;
        }
    }

    // ── Bank Service ──────────────────────────────────────────────────────────

    static class BankService {
        private final Map<String, CheckingAccount> accounts = new HashMap<>();

        public CheckingAccount openAccount(String ownerId, Money initialDeposit) {
            String id = "ACC-" + (accounts.size() + 1001);
            CheckingAccount acc = new CheckingAccount(id, ownerId, initialDeposit);
            accounts.put(id, acc);
            System.out.printf("Account opened: %s for owner %s, balance: %s%n",
                id, ownerId, initialDeposit);
            return acc;
        }

        public void transfer(CheckingAccount from, CheckingAccount to, Money amount) {
            from.debit(amount, "Transfer to " + to.accountId());
            to.credit(amount, "Transfer from " + from.accountId());
            System.out.printf("Transferred %s from %s to %s%n",
                amount, from.accountId(), to.accountId());
        }

        public void printStatement(CheckingAccount account) {
            System.out.printf("%n=== Statement: %s ===%n", account.accountId());
            account.history().forEach(t ->
                System.out.printf("  %-12s %-8s %s  %s%n",
                    t.id(), t.type(), t.amount(), t.description()));
            System.out.printf("  Current balance: %s%n", account.balance());
        }
    }

    // ── Main Demo ─────────────────────────────────────────────────────────────

    public static void main(String[] args) {
        BankService bank = new BankService();

        CheckingAccount alice = bank.openAccount("Alice", Money.of(1000, "USD"));
        CheckingAccount bob   = bank.openAccount("Bob",   Money.of(500,  "USD"));

        alice.deposit(Money.of(250, "USD"), "Salary");
        alice.withdraw(Money.of(100, "USD"), "Rent");
        bank.transfer(alice, bob, Money.of(200, "USD"));

        bank.printStatement(alice);
        bank.printStatement(bob);

        // Test frozen account
        alice.freeze();
        try {
            alice.withdraw(Money.of(50, "USD"), "Coffee");
        } catch (AccountFrozenException e) {
            System.out.println("Expected: " + e.getMessage());
        }

        // Test insufficient funds
        try {
            bob.withdraw(Money.of(10_000, "USD"), "Big purchase");
        } catch (InsufficientFundsException e) {
            System.out.println("Expected: " + e.getMessage());
        }
    }
}
```

---

### 12.3 UML Basics — Class Diagrams

```
Key relationships:
─────────────────────────────────────────────────────────────
Association    A ——————→ B     A uses B (has reference)
Aggregation    A ◇——————→ B    A has B, B can exist without A
Composition    A ◆——————→ B    A owns B, B cannot exist without A
Inheritance    A ————————▷ B   A extends B (IS-A)
Realization    A - - - -▷ B   A implements B (interface)
Dependency     A - - - -→ B   A uses B (method param/local var)

Multiplicity:
  1      exactly one
  0..1   zero or one (Optional)
  *      zero or more (List)
  1..*   one or more
  2..5   two to five

─────────────────────────────────────────────────────────────
BankService          CheckingAccount
  ──────────           ─────────────
  - accounts: Map  ◆──→ - accountId: String
  + openAccount()       - balance: Money ◆──→ Money
  + transfer()          - history: List<Transaction>
  + printStatement()    + deposit(Money): Transaction
                        + withdraw(Money): Transaction

Account <<interface>>
       ▲
       │ implements
  ─────┴──────────────
  CheckingAccount     SavingsAccount
─────────────────────────────────────────────────────────────
```

---

### 12.4 Refactoring Bad OOP to Good OOP

#### ❌ Before — Common OOP Smells

```java
// Smell 1: Long parameter list
class OrderService {
    void createOrder(String customerId, String customerName, String email,
                     String street, String city, String zip, String country,
                     List<String> itemIds, List<Integer> quantities,
                     String paymentType, String cardNumber, String cardExpiry) { ... }
}

// Smell 2: Switch on type tag (should be polymorphism)
class Shape {
    String type;
    double width, height, radius;
    double area() {
        return switch (type) {  // add new shape = modify this class
            case "CIRCLE"    -> Math.PI * radius * radius;
            case "RECTANGLE" -> width * height;
            default          -> throw new IllegalArgumentException(type);
        };
    }
}

// Smell 3: Data class with no behavior (anemic domain model)
class User {
    public String name;
    public String email;
    public String password;
    public boolean active;
    // All behavior is in UserService — coupling and duplication result
}
```

#### ✅ After — Refactored

```java
// Fix 1: Introduce parameter objects
record CustomerInfo(String id, String name, String email) {}
record Address(String street, String city, String zip, String country) {}
record PaymentInfo(String type, String cardNumber, String cardExpiry) {}
record OrderLine(String itemId, int quantity) {}

class OrderService {
    void createOrder(CustomerInfo customer, Address shipping,
                     List<OrderLine> lines, PaymentInfo payment) { ... }
}

// Fix 2: Polymorphism replaces switch
sealed interface Shape permits Circle, Rectangle {}
record Circle(double radius)        implements Shape {
    public double area() { return Math.PI * radius * radius; }
}
record Rectangle(double w, double h) implements Shape {
    public double area() { return w * h; }
}

// Fix 3: Behavior in the domain object (rich domain model)
class User {
    private final String id;
    private       String name;
    private final String email;
    private       String passwordHash;
    private       boolean active;

    // Behavior belongs here, not in a service
    public void activate()   { this.active = true; }
    public void deactivate() { this.active = false; }
    public boolean isActive() { return active; }

    public void changePassword(String currentHash, String newHash) {
        if (!this.passwordHash.equals(currentHash))
            throw new IllegalArgumentException("Current password incorrect");
        this.passwordHash = newHash;
    }

    public void updateName(String newName) {
        if (newName == null || newName.isBlank())
            throw new IllegalArgumentException("Name cannot be blank");
        this.name = newName;
    }
}
```

---

### 12.5 OOP Anti-Patterns

| Anti-Pattern | Description | Fix |
|-------------|-------------|-----|
| **God Class** | One class does everything (thousands of lines) | SRP decomposition |
| **Anemic Domain Model** | Classes are just data bags; all logic in services | Move behavior to domain objects |
| **Primitive Obsession** | Using `String` for email, money as `double`, etc. | Introduce Value Objects (`Email`, `Money`, `ISBN`) |
| **Long Parameter List** | Method with 7+ parameters | Introduce Parameter Object or Builder |
| **Data Clumps** | Same group of fields appear in multiple places | Extract to a class or record |
| **Feature Envy** | Method uses data from another class more than its own | Move method to the class it envies |
| **Inappropriate Intimacy** | Two classes know too much about each other's internals | Introduce interface or mediation |
| **Refused Bequest** | Subclass inherits methods it doesn't need | Prefer composition; check if IS-A is valid |
| **Sequential Coupling** | Methods must be called in specific order (no enforcement) | Use Builder or State machine |
| **Shotgun Surgery** | One change requires modifying many classes | SRP + proper encapsulation |
| **Speculative Generality** | Over-engineered "for the future" abstractions | YAGNI — simplify |
| **Magic Numbers** | `if (status == 3)` | Named constants or enums |
| **Constant Interface** | Interface with only constants | Use `static final` fields in a class |
| **Mutable Global State** | Static mutable fields shared everywhere | DI + immutability |

---

### 12.6 Interview Q&A — System Design

**Q: What is an anemic domain model and why is it considered an anti-pattern?**  
A: An anemic domain model has classes that are pure data holders (fields + getters/setters) with all business logic in separate service classes. It's an anti-pattern because it breaks encapsulation — the data and behavior that belong together are separated, leading to service classes knowing too much about the internals of domain objects, duplication of logic, and difficulty maintaining invariants.

**Q: What is a value object? Give an example.**  
A: A value object is an immutable object defined by its attributes rather than identity — two value objects with the same attributes are equal. Examples: `Money(100, "USD")`, `Email("alice@example.com")`, `ISBN("9780134685991")`. In Java 16+, records are the natural implementation.

**Q: How do you prevent shotgun surgery in an OOP design?**  
A: Shotgun surgery (a change requires editing many classes) signals poor cohesion. Fix it by: grouping related concepts into cohesive classes, encapsulating invariants inside the class that owns them, and using DI to decouple change points.

---

## PART 13 – ADVANCED JAVA TOPICS

> **Covers:** Annotations (custom + built-in), Reflection API, Serialization, equals/hashCode contract, Immutability patterns, Thread Safety in OOP, Wrapper classes/autoboxing, Java Module System (JPMS)

---

### 13.1 Annotations — Deep Dive

#### 📖 What Are Annotations?

Annotations are metadata attached to code elements (classes, methods, fields, parameters) that can be processed at compile time (APT), class-load time, or runtime (via Reflection). They do NOT change program behavior by themselves — a processor reads them and acts.

#### 📖 Built-In Annotations

```java
@Override          // Compiler: verify this actually overrides a superclass method
@Deprecated        // Compiler: warn callers this is outdated
@SuppressWarnings  // Compiler: suppress specific warning categories
@FunctionalInterface // Compiler: verify interface has exactly 1 abstract method
@SafeVarargs       // Compiler: suppress unchecked varargs warning (Java 7+)

// Java 8+ type annotations
@NonNull String name;      // Tool/compiler hint (requires JSR-305 or similar)
List<@NonNull String> list;
```

#### 📖 Meta-Annotations — Annotating Your Annotations

```java
@Retention(RetentionPolicy.RUNTIME)  // How long annotation survives
// SOURCE:  Discarded by compiler (e.g., @Override)
// CLASS:   In .class file, not visible to JVM at runtime (default)
// RUNTIME: In .class file AND visible via Reflection

@Target({ElementType.METHOD, ElementType.TYPE})  // Where annotation can be applied
// TYPE, FIELD, METHOD, PARAMETER, CONSTRUCTOR, LOCAL_VARIABLE,
// ANNOTATION_TYPE, PACKAGE, TYPE_PARAMETER, TYPE_USE, MODULE, RECORD_COMPONENT

@Documented    // Include in Javadoc
@Inherited     // Subclasses inherit this annotation from their superclass
@Repeatable(Container.class)  // Same annotation can appear multiple times on same element
```

#### 📖 Custom Annotation — Full Example

```java
import java.lang.annotation.*;
import java.lang.reflect.*;
import java.util.*;

// Custom validation annotation
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
@interface Validate {
    boolean notNull()  default true;
    int     minLength() default 0;
    int     maxLength() default Integer.MAX_VALUE;
    String  pattern()  default "";
    String  message()  default "Validation failed";
}

// Custom audit annotation
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@interface Audited {
    String action() default "EXECUTE";
    boolean logArgs() default false;
}

// Domain class using the annotations
class UserRegistration {
    @Validate(notNull = true, minLength = 2, maxLength = 50)
    private String name;

    @Validate(notNull = true, pattern = ".*@.*\\..*", message = "Must be a valid email")
    private String email;

    @Validate(minLength = 8, message = "Password must be at least 8 characters")
    private String password;

    UserRegistration(String name, String email, String password) {
        this.name = name; this.email = email; this.password = password;
    }

    // Getters
    String getName()     { return name;     }
    String getEmail()    { return email;    }
    String getPassword() { return password; }
}

// Annotation processor — reads @Validate at runtime via Reflection
class Validator {
    public static List<String> validate(Object obj) throws IllegalAccessException {
        List<String> errors = new ArrayList<>();
        Class<?> clazz = obj.getClass();

        for (Field field : clazz.getDeclaredFields()) {
            Validate v = field.getAnnotation(Validate.class);
            if (v == null) continue;

            field.setAccessible(true);
            Object value = field.get(obj);

            if (v.notNull() && value == null) {
                errors.add(field.getName() + ": must not be null");
                continue;
            }
            if (value instanceof String s) {
                if (s.length() < v.minLength())
                    errors.add("%s: %s (length %d < %d)".formatted(field.getName(), v.message(), s.length(), v.minLength()));
                if (s.length() > v.maxLength())
                    errors.add("%s: too long (max %d)".formatted(field.getName(), v.maxLength()));
                if (!v.pattern().isEmpty() && !s.matches(v.pattern()))
                    errors.add("%s: %s".formatted(field.getName(), v.message()));
            }
        }
        return errors;
    }
}

// Test it
class AnnotationDemo {
    public static void main(String[] args) throws Exception {
        UserRegistration valid   = new UserRegistration("Alice", "alice@example.com", "secureP@ss1");
        UserRegistration invalid = new UserRegistration("A",     "not-an-email",     "short");

        System.out.println("Valid errors: "   + Validator.validate(valid));
        System.out.println("Invalid errors: " + Validator.validate(invalid));
    }
}
```

---

### 13.2 Reflection API

#### 📖 What Reflection Does

Reflection lets you inspect and manipulate classes, methods, fields, and constructors at runtime — even if they are private.

```
java.lang.Class<T>        — entry point for all reflection
  getDeclaredFields()     — all fields (including private)
  getDeclaredMethods()    — all methods (including private)
  getDeclaredConstructors()
  getAnnotations()
  isAnnotationPresent()
  getSuperclass()
  getInterfaces()
  isSealed() / getPermittedSubclasses()
  isRecord()  / getRecordComponents()

Field.setAccessible(true)   — bypass access control
Method.invoke(obj, args)    — call any method
Constructor.newInstance()   — create without compile-time type
```

#### 🧪 Full Runnable Code — Reflection Use Cases

```java
import java.lang.reflect.*;
import java.util.*;

public class ReflectionDemo {

    record Person(String name, int age) {}

    @interface Injectable {}

    static class ServiceLocator {
        private final Map<Class<?>, Object> registry = new HashMap<>();
        <T> void register(Class<T> type, T instance) { registry.put(type, instance); }

        // Inject @Injectable fields into target object
        void inject(Object target) throws Exception {
            for (Field f : target.getClass().getDeclaredFields()) {
                if (f.isAnnotationPresent(Injectable.class)) {
                    f.setAccessible(true);
                    Object dep = registry.get(f.getType());
                    if (dep == null) throw new RuntimeException("No binding for " + f.getType().getSimpleName());
                    f.set(target, dep);
                    System.out.println("Injected " + dep.getClass().getSimpleName() + " into " + f.getName());
                }
            }
        }
    }

    interface UserService { String getUser(String id); }
    static class UserServiceImpl implements UserService {
        public String getUser(String id) { return "User-" + id; }
    }

    static class OrderController {
        @Injectable
        private UserService userService;

        public String processOrder(String userId) {
            return userService.getUser(userId) + " → order processed";
        }
    }

    public static void main(String[] args) throws Exception {
        // 1. Class inspection
        Class<?> personClass = Person.class;
        System.out.println("Name: "        + personClass.getSimpleName());
        System.out.println("Is record: "   + personClass.isRecord());
        System.out.println("Is sealed: "   + personClass.isSealed());
        System.out.println("Superclass: "  + personClass.getSuperclass().getSimpleName());
        System.out.println("Components: "  + Arrays.toString(personClass.getRecordComponents()));

        // 2. Access private field
        Field nameField = personClass.getDeclaredField("name");
        nameField.setAccessible(true);
        Person alice = new Person("Alice", 30);
        System.out.println("Private field via reflection: " + nameField.get(alice));

        // 3. Invoke method dynamically
        Method toString = personClass.getMethod("toString");
        System.out.println("toString via reflection: " + toString.invoke(alice));

        // 4. Create instance via reflection
        Constructor<?> ctor = personClass.getDeclaredConstructor(String.class, int.class);
        Person bob = (Person) ctor.newInstance("Bob", 25);
        System.out.println("Constructed: " + bob);

        // 5. DI via reflection
        ServiceLocator locator = new ServiceLocator();
        locator.register(UserService.class, new UserServiceImpl());

        OrderController controller = new OrderController();
        locator.inject(controller);
        System.out.println(controller.processOrder("user-42"));

        // 6. Inspect all public methods
        System.out.println("\nAll methods of String:");
        Arrays.stream(String.class.getMethods())
              .filter(m -> m.getName().startsWith("to"))
              .map(Method::getName)
              .distinct()
              .sorted()
              .forEach(n -> System.out.println("  " + n));
    }
}
```

---

### 13.3 Serialization and Deserialization

#### 📖 Java Object Serialization

`java.io.Serializable` is a marker interface. When a class implements it, objects can be written to a byte stream and reconstructed later.

```java
import java.io.*;
import java.util.*;

public class SerializationDemo {

    static class User implements Serializable {
        @Serial
        private static final long serialVersionUID = 1L;

        private final String name;
        private final String email;
        private transient String sessionToken;  // NOT serialized
        private transient int    cachedHash;    // NOT serialized

        User(String name, String email) {
            this.name  = name;
            this.email = email;
        }

        // Custom serialization (optional — for control)
        @Serial
        private void writeObject(ObjectOutputStream out) throws IOException {
            out.defaultWriteObject();
            out.writeUTF(email.toLowerCase());  // normalize on write
        }

        @Serial
        private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException {
            in.defaultReadObject();
            this.cachedHash = Objects.hash(name, email);  // recompute transient
        }

        @Override public String toString() { return "User[name=" + name + ", email=" + email + "]"; }
    }

    public static void main(String[] args) throws Exception {
        User original = new User("Alice", "Alice@Example.COM");

        // Serialize to byte array
        byte[] bytes;
        try (ByteArrayOutputStream bos = new ByteArrayOutputStream();
             ObjectOutputStream    oos = new ObjectOutputStream(bos)) {
            oos.writeObject(original);
            bytes = bos.toByteArray();
        }
        System.out.println("Serialized size: " + bytes.length + " bytes");

        // Deserialize
        User restored;
        try (ByteArrayInputStream bis = new ByteArrayInputStream(bytes);
             ObjectInputStream    ois = new ObjectInputStream(bis)) {
            restored = (User) ois.readObject();
        }
        System.out.println("Restored: " + restored);
    }
}
```

#### 📖 Modern Alternative — Records + Jackson/JSON

```java
// Java records with Jackson (preferred in modern code)
import com.fasterxml.jackson.databind.ObjectMapper;

record ProductDTO(String id, String name, double price) {}

ObjectMapper mapper = new ObjectMapper();
String json = mapper.writeValueAsString(new ProductDTO("p-1", "Widget", 9.99));
ProductDTO dto = mapper.readValue(json, ProductDTO.class);
```

#### 📖 Serialization Pitfalls

| Pitfall | Problem | Fix |
|---------|---------|-----|
| Missing `serialVersionUID` | Class change → `InvalidClassException` | Always declare explicit `serialVersionUID` |
| Serializing `Thread`, `Socket`, `InputStream` | `NotSerializableException` | Mark as `transient` |
| Sensitive data in stream | Passwords, keys written to disk/network | `transient` + explicit `writeObject` to encrypt |
| Deserializing untrusted data | Remote Code Execution (RCE) vulnerability | Use safe deserialization filters (JEP 290, Java 17 deserialization filters) |
| Version incompatibility | Added/removed fields break old serialized data | Increment `serialVersionUID` or use JSON/protobuf |

---

### 13.4 equals() and hashCode() — Contract Deep Dive

#### 📖 The Full Contract

**`equals()` contract (from `java.lang.Object`):**
1. **Reflexive:** `x.equals(x)` must be `true`
2. **Symmetric:** `x.equals(y)` ↔ `y.equals(x)`
3. **Transitive:** if `x.equals(y)` and `y.equals(z)`, then `x.equals(z)`
4. **Consistent:** multiple calls return same result (if object not modified)
5. **Null-safe:** `x.equals(null)` must return `false`, never throw NPE

**`hashCode()` contract:**
1. Consistent: same object returns same hash during same JVM run
2. **If `x.equals(y)`, then `x.hashCode() == y.hashCode()`** (CRITICAL)
3. If `!x.equals(y)`, same hash is allowed (collision is OK but bad for performance)

#### 🧪 Full Implementation

```java
import java.util.Objects;

// Correct equals + hashCode for a class with multiple fields
public final class Money {
    private final long   cents;
    private final String currency;

    public Money(long cents, String currency) {
        this.cents    = cents;
        this.currency = Objects.requireNonNull(currency, "currency");
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;                    // reflexivity optimization
        if (!(o instanceof Money m)) return false;     // null-safe + type check
        return cents == m.cents && currency.equals(m.currency);
    }

    @Override
    public int hashCode() {
        return Objects.hash(cents, currency);  // same fields as equals
    }
}

// Common mistake: comparing with getClass() vs instanceof
// getClass() — strict: Money.equals(SubMoney) returns false (symmetric-safe for inheritance)
// instanceof — flexible: allows subclasses to be equal to parent
// Recommendation: use instanceof with pattern matching (Java 16+)
```

#### 📖 Common Pitfalls

```java
// PITFALL 1: Equals without hashCode
class Point {
    int x, y;
    @Override public boolean equals(Object o) { ... }
    // Missing hashCode → HashSet.contains(new Point(1,2)) returns false!
}

// PITFALL 2: Mutable fields in hashCode
class Mutable {
    int value;
    @Override public int hashCode() { return value; }  // DANGER
    // If value changes after put() in HashMap → key is "lost"
}

// PITFALL 3: Using == for string comparison
"hello" == "hello"       // may be true (string pool) — UNRELIABLE
"hello".equals("hello")  // always correct
new String("hello") == new String("hello")  // false (different objects)
```

---

### 13.5 Thread Safety in OOP

#### 📖 The Three Thread-Safety Strategies

```java
// Strategy 1: Immutability (safest — no synchronization needed)
public final class ImmutableCounter {
    private final int count;
    ImmutableCounter(int count)    { this.count = count; }
    ImmutableCounter increment()   { return new ImmutableCounter(count + 1); }
    int get()                      { return count; }
}

// Strategy 2: java.util.concurrent atomics (lock-free for single variables)
import java.util.concurrent.atomic.*;
class AtomicCounter {
    private final AtomicInteger count = new AtomicInteger(0);
    public int increment() { return count.incrementAndGet(); }
    public int get()       { return count.get(); }
}

// Strategy 3: synchronized (for compound operations or multiple variables)
class SynchronizedBankAccount {
    private long balance;

    public synchronized void deposit(long amount) {
        balance += amount;
    }

    public synchronized boolean withdraw(long amount) {
        if (balance < amount) return false;
        balance -= amount;
        return true;
    }

    public synchronized long balance() { return balance; }
}
```

#### 📖 Volatile vs Synchronized vs Atomic

| | `volatile` | `synchronized` | `AtomicInteger` |
|--|-----------|--------------|---------------|
| Visibility | ✅ yes | ✅ yes | ✅ yes |
| Atomicity (read-modify-write) | ❌ no | ✅ yes | ✅ yes |
| Mutual exclusion | ❌ no | ✅ yes | ❌ no (lock-free CAS) |
| Performance | fastest | slowest | middle |
| Use for | flags, status | compound ops | single-variable counters |

#### 📖 Thread-Safe Collections

```java
// Prefer java.util.concurrent over synchronized wrappers:
ConcurrentHashMap<String, Integer>  map   = new ConcurrentHashMap<>();
CopyOnWriteArrayList<String>         list  = new CopyOnWriteArrayList<>();
BlockingQueue<Task>                  queue = new LinkedBlockingQueue<>(100);
ConcurrentSkipListSet<Integer>       set   = new ConcurrentSkipListSet<>();

// ConcurrentHashMap advanced ops (atomic compute):
map.compute("key", (k, v) -> v == null ? 1 : v + 1);  // atomic increment
map.merge("key", 1, Integer::sum);                     // same effect
```

---

### 13.6 Wrapper Classes and Autoboxing

#### 📖 The Wrapper Hierarchy

```
java.lang.Number
  ├── Byte, Short, Integer, Long
  ├── Float, Double
  └── BigInteger, BigDecimal (arbitrary precision)

java.lang.Boolean, Character — extend Object directly
```

#### 📖 Autoboxing and Unboxing

```java
// Autoboxing: primitive → wrapper (compiler inserts Integer.valueOf())
Integer boxed = 42;           // Integer.valueOf(42)
List<Integer> list = new ArrayList<>();
list.add(5);                  // list.add(Integer.valueOf(5))

// Unboxing: wrapper → primitive (compiler inserts .intValue())
int unboxed = boxed;          // boxed.intValue()
int sum = list.get(0) + 1;    // list.get(0).intValue() + 1

// DANGER: NullPointerException on unboxing null
Integer n = null;
int x = n;  // throws NPE — n.intValue() on null reference
```

#### 📖 Integer Cache — The `==` Trap

```java
// Integer caches values -128 to 127 (configurable via JVM flag)
Integer a = 127; Integer b = 127;
System.out.println(a == b);   // true — same cached instance

Integer c = 128; Integer d = 128;
System.out.println(c == d);   // false — different instances!
System.out.println(c.equals(d)); // true — always use equals()
```

#### 📖 Useful Wrapper Methods

```java
// Parsing
int    i = Integer.parseInt("42");
double d = Double.parseDouble("3.14");
int    hex = Integer.parseInt("FF", 16);  // 255
int    bin = Integer.parseInt("1010", 2); // 10

// Conversion
String hex2  = Integer.toHexString(255);  // "ff"
String bin2  = Integer.toBinaryString(10); // "1010"
String oct   = Integer.toOctalString(8);  // "10"

// Math utilities
int max = Math.max(3, 7);
int min = Math.min(3, 7);
Math.abs(-5);     // 5
Math.pow(2, 10);  // 1024.0
Math.sqrt(16.0);  // 4.0
Math.ceil(3.1);   // 4.0
Math.floor(3.9);  // 3.0
Math.round(3.5);  // 4

// Integer bit operations
Integer.bitCount(255);      // 8 (number of 1 bits)
Integer.highestOneBit(100); // 64
Integer.numberOfLeadingZeros(1); // 31
Integer.reverse(1);         // reverse bit order
```

---

### 13.7 Java Module System — JPMS (Java 9)

#### 📖 What the Module System Provides

The Java Platform Module System (JPMS) gives each JAR a module descriptor that explicitly declares:
- What packages it **exports** (available to other modules)
- What other modules it **requires** (dependencies)
- What services it **provides** / **uses**

```
// module-info.java (in root of source tree)
module com.myapp.service {
    requires java.net.http;                // JDK module
    requires com.fasterxml.jackson.databind; // 3rd party module

    exports com.myapp.service.api;         // public API — accessible to all
    exports com.myapp.service.internal     // internal — accessible only to admin module
        to  com.myapp.admin;

    opens com.myapp.service.model          // open for reflection (e.g., Jackson)
        to com.fasterxml.jackson.databind;

    provides com.myapp.service.api.UserService  // ServiceLoader SPI
        with com.myapp.service.impl.UserServiceImpl;
    uses    com.myapp.plugin.Plugin;       // consume plugins via ServiceLoader
}
```

#### 📖 Key Benefits

| Without Modules | With Modules |
|----------------|-------------|
| Any code can access any public class | Must be in exported package to access |
| Deep JDK internals accessible (`sun.misc.Unsafe`) | JDK internals hidden by default |
| Classpath ordering governs visibility | Explicit dependency graph |
| Split packages silently possible | Split packages prevented |
| No encapsulation at JAR level | Strong encapsulation at module level |

---

### 13.8 Common Mistakes — Advanced Topics

| Topic | Mistake | Fix |
|-------|---------|-----|
| Annotations | `@Retention(CLASS)` when you need runtime processing | Use `@Retention(RUNTIME)` |
| Reflection | Calling `getDeclaredField` without `setAccessible(true)` | Add `setAccessible(true)` for private fields |
| Reflection | Using reflection in hot paths | Cache `Method`/`Field` objects; consider code generation |
| Serialization | Deserializing from untrusted streams | Use deserialization filter API (JDK 17+) |
| Serialization | No `serialVersionUID` | Always declare explicitly |
| equals/hashCode | Using `==` for object comparison | Use `equals()` always |
| equals/hashCode | `equals()` without `hashCode()` | Override both together |
| Autoboxing | `null` Long/Integer unboxed in arithmetic | Null-check before unboxing |
| Autoboxing | `Integer ==` comparison outside cache range | Use `equals()` always for wrappers |
| Thread safety | Using `HashMap` from multiple threads | Use `ConcurrentHashMap` |
| Thread safety | `synchronized` on `this` when `this` reference escapes | Use a private lock object |
| Modules | Splitting a package across two modules | Merge modules or rename packages |

---

### 13.9 Best Practices — Advanced Topics

1. **Annotations belong to the framework layer** — don't put runtime annotation processing in core domain logic.
2. **Cache `Method` / `Field` / `Constructor` objects** — reflection lookup is expensive; retrieval is fast.
3. **Prefer records over custom serializable classes** — records + Jackson/JSON is safer and clearer than Java serialization.
4. **Always declare `serialVersionUID`** explicitly — don't rely on the compiler's auto-generated value.
5. **Override both `equals()` AND `hashCode()`** — never one without the other.
6. **Use `Objects.equals(a, b)` and `Objects.hash(...)`** — handles nulls safely.
7. **Prefer atomic types over `synchronized` for single-variable counters** — `AtomicLong`, `LongAdder`.
8. **Make domain classes immutable by default** — thread safety comes for free.
9. **Use `Integer.valueOf()` caching awareness** — always use `.equals()`, never `==` for wrapper types.
10. **Module system for new libraries** — declare `module-info.java` to enforce clean API boundaries.

---

### 13.10 Interview Q&A — Advanced Topics

**Q: What is the difference between `getDeclaredFields()` and `getFields()` in Reflection?**  
A: `getDeclaredFields()` returns ALL fields declared in the class (including private), but NOT inherited fields. `getFields()` returns only `public` fields, including inherited ones from superclasses. Use `getDeclaredFields()` + `setAccessible(true)` for full access.

**Q: What is `serialVersionUID` and what happens if you don't declare it?**  
A: `serialVersionUID` is a version number stored in the serialized stream. When deserializing, the JVM checks that the class's current `serialVersionUID` matches the one in the stream. If you don't declare it, the compiler auto-generates one from the class structure — any code change (add/remove field) regenerates it, making all existing serialized objects invalid with `InvalidClassException`.

**Q: What is the `transient` keyword?**  
A: `transient` tells the serialization mechanism to skip that field — it is NOT written to the stream. Use for: sensitive data (passwords, keys), non-serializable types (Threads, Sockets), cached/derived values that can be recomputed. On deserialization, `transient` fields get their type's default value (0, false, null).

**Q: Why is the `==` operator unreliable for comparing Integer objects?**  
A: `Integer` caches instances for values -128 to 127. Within this range, `Integer.valueOf(n)` always returns the same cached object, so `==` works. Outside this range, new objects are created, so `==` compares references (not values). Always use `.equals()` for object comparisons.

**Q: What is the difference between `volatile` and `synchronized`?**  
A: `volatile` guarantees visibility — writes to a volatile variable are immediately visible to all threads (no CPU cache). But it does NOT guarantee atomicity for compound operations (read-modify-write). `synchronized` guarantees both visibility AND mutual exclusion — only one thread executes the block at a time. For a simple flag (`boolean running`), `volatile` is sufficient. For `count++` (read, add, write), you need `synchronized` or `AtomicInteger`.

**Q: What is the Java Module System and what problem does it solve?**  
A: JPMS (Java 9+) addresses the lack of encapsulation at the JAR level. Before modules, any public class was accessible to any other JAR on the classpath — internal implementation details were exposed. Modules enforce: explicit exports (only declared packages are accessible), explicit dependencies (`requires`), and strong encapsulation (private packages stay private). This enables better security, simpler tooling, and clear API boundaries for large codebases.

**Q: How do custom annotations work at runtime?**  
A: Annotations with `@Retention(RUNTIME)` are preserved in bytecode and accessible via `Class.getAnnotation()`, `Method.getAnnotation()`, etc. A framework scans for annotated elements using Reflection, reads the annotation's attributes, and executes logic based on them (e.g., validation, injection, routing). This is how Spring's `@Autowired`, `@RequestMapping`, and JPA's `@Entity` work.

---

# PART 14 – CONCURRENCY & MULTITHREADING

> Concurrency is the discipline of orchestrating multiple sequences of work that compete for the same hardware. In Java, that means multiple **threads** sharing a single JVM heap, racing for CPU cores, and either cooperating cleanly (correct, fast software) or stepping on each other (race conditions, deadlocks, mysterious bugs that only show up in production). This part covers everything from `Thread` and `synchronized` to the modern `java.util.concurrent` toolkit and Java 21 Virtual Threads.

---

## 14.1 Process vs Thread — Foundations

### 📖 Definition

- **Process:** An independent instance of a running program. Each process has its own virtual address space, file descriptors, and OS-level handles. Processes are isolated by the operating system.
- **Thread:** A unit of execution that lives **inside** a process. Threads of the same process share the heap, code, and file descriptors of that process — but each thread has its own program counter, stack, and registers.

A Java program starts as a **single process** running the JVM. Inside that process, the `main` thread runs first; you spawn additional threads using the `Thread` API or any of the higher-level constructs covered in this part.

---

### 💡 Why It Exists

Two reasons threads exist on top of the OS-level process abstraction:

1. **Throughput** — One CPU thread can only execute one instruction stream at a time. A 16-core machine has 16 hardware threads available; a single-threaded process can only ever use one of them. Multithreading turns wall-clock time into elapsed CPU time × cores.
2. **Responsiveness** — A UI thread doing network I/O blocks the UI. Background threads doing the I/O while the UI thread paints frames make an app feel snappy. Same idea on the server: one HTTP request shouldn't make the others wait.

---

### 🌍 Real-World Analogy

A **restaurant** is a process. The kitchen, the dining room, the cash register — all shared facilities (the process's memory). Each **waiter** is a thread: they all use the same kitchen and POS system, but each waiter has their own notepad (their thread stack) and is taking orders independently. Hire more waiters → serve more tables in parallel. Two waiters trying to grab the same plate at the same time → race condition.

---

### 🔍 Deep Technical Explanation

| Aspect | Process | Thread |
|---|---|---|
| Address space | Private | Shared with siblings |
| Switching cost | High (TLB flush, swap maps) | Low (just registers + stack) |
| Communication | IPC: pipes, sockets, shared memory | Direct via shared variables |
| Creation cost | Slow (fork + exec) | Fast (kernel + stack alloc) |
| Crash blast radius | Kills only that process | Crashes the whole process |
| OS scheduler unit | Yes (older kernels) | Yes (modern kernels) |

In the JVM, every Java thread maps to one **OS-level thread** (until Virtual Threads — see §14.14). The JVM itself owns several internal threads: Garbage Collector, JIT Compiler, Finalizer, Signal Dispatcher.

```
JVM Process
├── main thread                 (your code starts here)
├── GC threads                  (parallel collectors)
├── JIT compiler thread
├── Finalizer thread
├── Signal Dispatcher
└── application threads         (Thread, ExecutorService, etc.)
```

`jstack <pid>` dumps the full thread list of a running JVM — useful in production for diagnosing hangs.

---

### 💻 Inspecting Threads at Runtime

```java
public class ThreadIntro {
    public static void main(String[] args) {
        Thread main = Thread.currentThread();
        System.out.println("Name:     " + main.getName());          // "main"
        System.out.println("ID:       " + main.threadId());         // numeric, unique per JVM run
        System.out.println("State:    " + main.getState());         // RUNNABLE
        System.out.println("Priority: " + main.getPriority());      // 5 (NORM_PRIORITY)
        System.out.println("Daemon?:  " + main.isDaemon());         // false
        System.out.println("Group:    " + main.getThreadGroup().getName()); // "main"
    }
}
```

`Thread.getAllStackTraces()` returns every live thread in the JVM — the building block for monitoring tools.

---

## 14.2 Creating Threads — Thread, Runnable, Callable

### 📖 Definition

Java offers four ways to create a thread, in increasing order of modernity:

1. **Extend `Thread`** — override `run()`, then `start()` it.
2. **Implement `Runnable`** — pass to a `Thread` constructor.
3. **Implement `Callable<V>`** — same as `Runnable` but returns a value and can throw checked exceptions; submitted to an `ExecutorService`.
4. **`Executors` / `ExecutorService`** — submit tasks; the framework manages threads (preferred).

All four end up running on an OS thread under the hood — they differ in ergonomics and lifecycle ownership.

---

### 💻 The Four Patterns

```java
// 1. Extend Thread (legacy — avoid in new code)
class PrinterThread extends Thread {
    @Override public void run() {
        System.out.println("Hi from " + Thread.currentThread().getName());
    }
}
new PrinterThread().start();   // start(), NOT run() — see pitfall below

// 2. Runnable (preferred when you control thread creation)
Thread t = new Thread(() -> System.out.println("Hi from runnable"), "worker-1");
t.start();
t.join();   // wait for completion

// 3. Callable<V> (when you need a return value)
Callable<Integer> task = () -> 1 + 2;
ExecutorService exec = Executors.newSingleThreadExecutor();
Future<Integer> fut = exec.submit(task);
Integer result = fut.get();    // blocks until done — returns 3
exec.shutdown();

// 4. Direct executor.submit (most idiomatic)
ExecutorService pool = Executors.newFixedThreadPool(4);
pool.submit(() -> doWork());                          // fire and forget
Future<String> r = pool.submit(() -> compute());      // with result
pool.shutdown();
```

---

### ⚠️ The `start()` vs `run()` Pitfall

```java
new Thread(() -> System.out.println(Thread.currentThread().getName())).run();
//                                                                    ^^^^^
// Prints "main" — there is NO new thread. run() is just a method call.

new Thread(() -> System.out.println(Thread.currentThread().getName())).start();
// Prints "Thread-0" — run() executes on the new OS thread.
```

`start()` does the heavy lifting (allocates a stack, registers with the scheduler, calls `run()` on the new thread). `run()` alone is just a regular method invocation on the calling thread.

---

### 🌍 Why `Runnable` Beats Extending `Thread`

| `extends Thread` | `implements Runnable` |
|---|---|
| Burns your single inheritance slot | Frees you to extend something else |
| Couples *what to do* with *how to run it* | Cleanly separates the task from its executor |
| Hard to reuse (one thread per task) | Pass the same Runnable to many threads, or to an executor pool |
| Pre-Java 5 style | Modern, lambda-friendly |

In any code written today, you almost always use `Runnable` (or the higher-level `ExecutorService`) and rarely create raw `Thread` objects.

---

### 💡 Daemon Threads

```java
Thread t = new Thread(() -> { while (true) heartbeat(); });
t.setDaemon(true);   // must be called BEFORE start()
t.start();
```

A daemon thread does **not** keep the JVM alive — when all non-daemon threads finish, the JVM exits even if daemons are still running. Use for background bookkeeping (GC, log flushers, metrics emitters). The `main` thread is non-daemon; threads inherit daemon status from their creator unless overridden.

---

## 14.3 Thread Lifecycle — All Six States

### 📖 Definition

A Java thread is always in exactly one of six states defined by `Thread.State`:

| State | Trigger |
|---|---|
| `NEW` | Created (`new Thread(...)`) but `start()` not called yet |
| `RUNNABLE` | `start()` called; the thread is either executing or ready-to-execute waiting on a CPU core |
| `BLOCKED` | Trying to enter a `synchronized` block whose monitor is held by another thread |
| `WAITING` | Inside `wait()`, `join()`, or `LockSupport.park()` with no timeout — must be woken by another thread |
| `TIMED_WAITING` | Same as `WAITING` but with a deadline (`sleep(ms)`, `wait(ms)`, `join(ms)`, `parkNanos`) |
| `TERMINATED` | `run()` returned (normally or via uncaught exception) |

---

### 🔄 The State Diagram

```
                     start()
        NEW ─────────────────────────► RUNNABLE
                                       │  ▲   ▲
                                       │  │   │ notify / unpark
                  acquire monitor lock │  │   │
                                       ▼  │   │
                                   BLOCKED │   │
                                           │   │
                          wait() / park()  │   │
                                           ▼   │
                                       WAITING │
                                           │   │
                          wait(ms) / sleep │   │ timeout expires
                                           ▼   │
                                  TIMED_WAITING
                                       │
                          run() completes / throws
                                       ▼
                                  TERMINATED
```

Note: there is **no** `RUNNING` state. `RUNNABLE` covers both "actually on a CPU core right now" and "ready to run, waiting for the OS scheduler". From the JVM's point of view they're indistinguishable.

---

### 💻 Observing Each State

```java
Object lock = new Object();

Thread t = new Thread(() -> {
    synchronized (lock) {
        try { lock.wait(); } catch (InterruptedException ignored) {}
    }
});

System.out.println(t.getState());  // NEW
t.start();
Thread.sleep(50);
System.out.println(t.getState());  // WAITING (inside lock.wait())

synchronized (lock) { lock.notify(); }
t.join();
System.out.println(t.getState());  // TERMINATED
```

`jstack`, VisualVM, and your IDE's debugger all surface these states for live diagnosis.

---

### 💡 Sleep, Yield, Interrupt, Join

| Method | Effect |
|---|---|
| `Thread.sleep(ms)` | TIMED_WAITING for `ms` milliseconds. Releases CPU but **not** any locks. |
| `Thread.yield()` | Hint to the scheduler that the current thread is willing to give up CPU. Almost never needed in modern code. |
| `t.interrupt()` | Sets `t`'s interrupt flag. If `t` is in WAITING / TIMED_WAITING / sleeping, throws `InterruptedException`. The cooperative cancellation primitive. |
| `t.join()` | Current thread blocks until `t` is TERMINATED. Used to wait for a worker to finish. |
| `t.isInterrupted()` | Read the interrupt flag without clearing it. |
| `Thread.interrupted()` | Read AND clear the interrupt flag (static). |

```java
Thread worker = new Thread(() -> {
    while (!Thread.currentThread().isInterrupted()) {
        // long-running work
        if (someCondition) break;
    }
});
worker.start();
// later:
worker.interrupt();   // signals the worker to stop cooperatively
worker.join();
```

---

## 14.4 Synchronization — `synchronized`, Monitors, Intrinsic Locks

### 📖 Definition

`synchronized` is Java's built-in mutual-exclusion primitive. Every Java object has an **intrinsic lock** (also called **monitor**) associated with it. Only one thread at a time can hold an object's monitor; others trying to acquire it are placed in the `BLOCKED` state until the holder releases it.

```java
synchronized (someObject) {        // acquire someObject's monitor (blocks if held)
    // critical section
}                                  // release monitor (always, even if exception thrown)
```

Two convenience forms compile to the same bytecode:

```java
public synchronized void m() { ... }   // synchronized(this)
public static synchronized void s() { ... }  // synchronized(MyClass.class)
```

---

### 💡 Why It Exists — The Race Condition

Without synchronization:

```java
class Counter {
    private int n = 0;
    public void inc() { n++; }   // NOT thread-safe
    public int get() { return n; }
}

// Two threads each calling inc() 10,000 times → final value is < 20,000.
// n++ is actually three operations: read n → add 1 → write n.
// Two threads can read the same value, both add 1, both write back → one increment lost.
```

`synchronized` makes the read-modify-write **atomic** with respect to other synchronized blocks on the same monitor.

```java
public synchronized void inc() { n++; }   // thread-safe
```

---

### 🔍 What the JVM Actually Does

`synchronized (obj)` compiles to two bytecodes: `monitorenter` and `monitorexit`. At runtime, the JVM maintains for each object:

- A reference to the owning thread (or null if unlocked).
- A recursion count (Java monitors are **reentrant** — the same thread can re-enter the same monitor; the count increments on enter, decrements on exit, lock is released only when count hits 0).
- A queue of threads BLOCKED waiting to acquire it.

Modern JVMs use several optimisations:
- **Biased locking** — once a thread acquires a monitor, a flag is set saying "this thread owns it" so subsequent locks by the same thread cost nearly nothing. Removed in newer JVMs (JDK 15+) due to maintenance burden.
- **Lock coarsening** — JIT merges adjacent synchronized blocks on the same lock.
- **Lock elision** — JIT removes synchronization on objects proven to never escape the current thread.

---

### ⚠️ Don't Synchronize on These

```java
synchronized (myString) { ... }     // ❌ String is interned; another piece of code may share the lock by accident
synchronized (Boolean.TRUE) { ... } // ❌ Same — there's only one Boolean.TRUE in the JVM
synchronized (intVar) { ... }       // ❌ Auto-boxing creates a new Integer each time → no mutual exclusion
synchronized (this.lock = new Object()) { ... }  // ❌ The lock object is recreated every call
```

Use a **dedicated, private, final** lock object:

```java
class Account {
    private final Object lock = new Object();
    private long balance;
    public void deposit(long amount) {
        synchronized (lock) { balance += amount; }
    }
}
```

This pattern (private final lock) is preferred over `synchronized this` because external code can't accidentally lock on your instance and break your contract.

---

## 14.5 The Java Memory Model — `volatile`, Happens-Before

### 📖 Definition

The **Java Memory Model (JMM)** is the spec that says exactly what a thread is allowed to see when reading a variable that another thread wrote. Without it, the JIT and CPU are free to reorder reads and writes for performance — leading to one thread seeing partial or stale data.

`volatile` is a keyword on a field that:
1. Guarantees **visibility** — a write to a `volatile` field is immediately flushed to main memory; a read always reads the latest value (no thread-local CPU cache).
2. Establishes **happens-before** — everything done before a volatile write is visible to a thread that subsequently reads the same volatile field.

`volatile` does **not** make compound operations atomic. `volatile int n; n++;` is still a race condition (read + add + write are three separate steps).

---

### 💡 The Visibility Bug

```java
class Stopper {
    private boolean running = true;   // NOT volatile
    public void run() {
        while (running) doWork();    // may NEVER see the update from another thread
    }
    public void stop() { running = false; }
}
```

Without `volatile`, the JIT can hoist the read out of the loop (`while (true)` after optimisation) — `running = false` from another thread is never observed and `run()` loops forever. Mark `running` `volatile` and the read happens every iteration; the loop exits.

---

### 🌍 Real-World Analogy

Think of two clerks updating the same paper ledger from local notebooks. Without rules, each clerk works from their own notebook all day and only writes back to the master ledger at closing time — meanwhile they each think they have the latest balance. `volatile` is the rule "every read goes to the master ledger, every write goes to the master ledger". Slower than working from your notebook, but everyone sees the same numbers.

---

### 🔗 Happens-Before Relations

The JMM defines specific orderings:

| Happens-before | Meaning |
|---|---|
| Program order within a thread | Statements earlier in source code happen-before later ones |
| Monitor lock release → subsequent acquire (same monitor) | Everything before `monitorexit` is visible to the next thread to `monitorenter` |
| Volatile write → subsequent volatile read of same field | Same as above, without the lock |
| `Thread.start()` → first action of the new thread | Setup before `start()` is visible inside `run()` |
| Last action of a thread → another thread's successful `join()` | Joiner sees everything the joined thread did |
| Constructor end → first read of a final field by another thread | Final fields are guaranteed to be fully constructed |

If your code does **not** establish a happens-before edge between a write and a read across threads, the read may legally return a stale or partially-constructed value.

---

### 💻 Double-Checked Locking — Why You Need `volatile`

```java
class LazyConfig {
    private static volatile Config instance;          // volatile is required
    public static Config get() {
        Config local = instance;
        if (local == null) {
            synchronized (LazyConfig.class) {
                local = instance;
                if (local == null) {
                    local = new Config();
                    instance = local;
                }
            }
        }
        return local;
    }
}
```

Without `volatile`, another thread can see `instance != null` BEFORE the constructor of `Config` has finished — it gets a partially-initialised object. Volatile + happens-before guarantees the constructor body is complete by the time another thread sees the non-null reference.

In practice, prefer the **holder idiom** — simpler and equally lazy:

```java
class LazyConfig {
    private LazyConfig() {}
    private static class Holder { static final Config INSTANCE = new Config(); }
    public static Config get() { return Holder.INSTANCE; }
}
```

The JVM guarantees class initialisation is thread-safe and lazy.

---

## 14.6 Inter-Thread Communication — `wait` / `notify` / `notifyAll`

### 📖 Definition

`wait()`, `notify()`, and `notifyAll()` are methods on `Object` that let threads coordinate via a monitor's wait set. They MUST be called while holding the monitor (i.e., inside a `synchronized` block on the same object).

| Method | Effect |
|---|---|
| `obj.wait()` | Releases `obj`'s monitor, parks the current thread on `obj`'s wait set, transitions to WAITING. |
| `obj.wait(ms)` | Same, but TIMED_WAITING — wakes after `ms` even without a notify. |
| `obj.notify()` | Wakes one (arbitrary) thread from `obj`'s wait set. The woken thread re-acquires the monitor before its `wait()` returns. |
| `obj.notifyAll()` | Wakes all waiting threads on `obj`. They race to re-acquire the monitor; only one runs at a time. |

---

### 💻 Producer / Consumer with `wait` / `notify`

```java
class BoundedBuffer<T> {
    private final Queue<T> q = new ArrayDeque<>();
    private final int capacity;

    public BoundedBuffer(int capacity) { this.capacity = capacity; }

    public synchronized void put(T item) throws InterruptedException {
        while (q.size() == capacity) wait();  // WHILE — see Spurious Wakeup pitfall
        q.add(item);
        notifyAll();                           // wake any consumers
    }

    public synchronized T take() throws InterruptedException {
        while (q.isEmpty()) wait();
        T item = q.remove();
        notifyAll();                           // wake any producers
        return item;
    }
}
```

---

### ⚠️ Three Classic Pitfalls

1. **Always `while`, never `if`** — spurious wakeups are allowed by the JMM. After `wait()` returns, re-check the condition.

   ```java
   while (q.isEmpty()) wait();    // ✅
   if    (q.isEmpty()) wait();    // ❌ may proceed when q is still empty
   ```

2. **`notify()` vs `notifyAll()`** — `notify()` wakes one arbitrary thread. If you have producers and consumers waiting on the same monitor, the wrong one might wake (consumer wakes consumer, both still waiting for a producer). Use `notifyAll()` unless you're sure exactly one type of thread is waiting.

3. **Calling outside a synchronized block** — `IllegalMonitorStateException`. The compiler can't enforce this; it's a runtime check.

---

### 💡 Modern Replacement — `BlockingQueue`

The producer/consumer pattern above is simpler with `java.util.concurrent.BlockingQueue`:

```java
BlockingQueue<String> q = new ArrayBlockingQueue<>(100);
q.put(item);     // blocks if full
String x = q.take();   // blocks if empty
```

For new code, prefer the high-level concurrency utilities (§14.9 / §14.10) over raw `wait`/`notify`. The latter is still on every interview slide and worth knowing.

---

## 14.7 Explicit Locks — `ReentrantLock`, `ReadWriteLock`, `StampedLock`

### 📖 Definition

`java.util.concurrent.locks.Lock` is an interface offering features `synchronized` doesn't:

- **Try-lock with timeout** — `tryLock(2, SECONDS)` instead of blocking forever.
- **Interruptible acquire** — `lockInterruptibly()` aborts if the thread is interrupted while waiting.
- **Fairness** — `new ReentrantLock(true)` queues threads in arrival order (vs. unfair, which is faster but starvation-prone).
- **Multiple condition variables per lock** — `lock.newCondition()` gives you a wait set; you can have separate "notFull" and "notEmpty" conditions on the same lock.

---

### 💻 ReentrantLock — Like `synchronized` but Better

```java
private final ReentrantLock lock = new ReentrantLock();
private long balance;

public void deposit(long amount) {
    lock.lock();
    try {
        balance += amount;
    } finally {
        lock.unlock();   // MANDATORY — synchronized doesn't need this
    }
}

public boolean tryDeposit(long amount) {
    if (!lock.tryLock()) return false;   // doesn't block
    try { balance += amount; return true; }
    finally { lock.unlock(); }
}
```

**Always** put the matching `unlock()` in a `finally`. With `synchronized`, the JVM releases the monitor automatically on any path out of the block; with explicit locks you're on your own — forget the unlock and you've created a permanent deadlock.

---

### 💻 ReadWriteLock — Many Readers, One Writer

When reads vastly outnumber writes (e.g., a config cache), `ReentrantReadWriteLock` lets unlimited readers run concurrently while writers get exclusive access:

```java
private final ReadWriteLock rw = new ReentrantReadWriteLock();
private final Map<String, String> cache = new HashMap<>();

public String get(String k) {
    rw.readLock().lock();
    try { return cache.get(k); }
    finally { rw.readLock().unlock(); }
}

public void put(String k, String v) {
    rw.writeLock().lock();
    try { cache.put(k, v); }
    finally { rw.writeLock().unlock(); }
}
```

Writers block readers; readers block writers; readers don't block readers. If you write more than ~10% of the time, the bookkeeping overhead can outweigh the benefit — measure before adopting.

---

### 💡 StampedLock (Java 8) — Optimistic Reading

`StampedLock` adds an **optimistic** read mode: read without acquiring any lock, then verify the stamp wasn't bumped by a writer. If it was, retry under a regular read lock.

```java
private final StampedLock lock = new StampedLock();
private double x, y;

public double distance() {
    long stamp = lock.tryOptimisticRead();
    double dx = x, dy = y;
    if (!lock.validate(stamp)) {
        stamp = lock.readLock();
        try { dx = x; dy = y; } finally { lock.unlockRead(stamp); }
    }
    return Math.hypot(dx, dy);
}
```

Best for read-heavy, very-low-write structures where even the read-lock overhead matters. Not reentrant — you can't recursively acquire it.

---

## 14.8 Atomic Classes — `java.util.concurrent.atomic`

### 📖 Definition

The `java.util.concurrent.atomic` package contains classes that provide lock-free, thread-safe single-variable operations using CPU-level **compare-and-swap (CAS)** instructions.

| Class | Purpose |
|---|---|
| `AtomicInteger`, `AtomicLong`, `AtomicBoolean` | Atomic primitives |
| `AtomicReference<V>` | Atomic object reference |
| `AtomicIntegerArray`, `AtomicLongArray`, `AtomicReferenceArray<V>` | Atomic per-element access for arrays |
| `AtomicStampedReference<V>` | Reference + version counter (solves the ABA problem) |
| `LongAdder`, `LongAccumulator` (Java 8) | High-contention counters with sharded internal state |

CAS works like this in pseudo-code:

```
boolean casInt(int* addr, int expected, int newValue):
    if (*addr == expected):  *addr = newValue; return true
    else:                    return false
```

This is one CPU instruction (`LOCK CMPXCHG` on x86). The atomic classes loop on CAS: read current value, compute new, CAS — retry if another thread changed it in between.

---

### 💻 AtomicInteger Replaces `synchronized` for Counters

```java
// synchronized version — simple, slower under contention
class SyncCounter {
    private int n;
    public synchronized void inc() { n++; }
    public synchronized int get() { return n; }
}

// atomic version — lock-free, faster under contention
class AtomicCounter {
    private final AtomicInteger n = new AtomicInteger();
    public void inc() { n.incrementAndGet(); }
    public int get() { return n.get(); }
}
```

For very high contention (many threads each incrementing thousands of times per second), even AtomicInteger becomes a bottleneck because every CAS retry burns a cache line ping. `LongAdder` shards internal state across cells; threads update different cells; reads sum them. Faster writes, slightly slower reads — perfect for monitoring counters.

```java
LongAdder hits = new LongAdder();
// in many threads:
hits.increment();
// occasionally:
long total = hits.sum();
```

---

### ⚠️ The ABA Problem

A thread reads a reference, computes for a while, then CAS-swaps. Between read and CAS, another thread changes the value to B and back to A. Your CAS succeeds — but the underlying state changed in a way you didn't notice. Use `AtomicStampedReference` (or `AtomicMarkableReference`) when this matters; the version counter detects intermediate changes.

---

## 14.9 Thread-Safe Collections — `ConcurrentHashMap`, `CopyOnWriteArrayList`, `BlockingQueue`

### 📖 Why the Default Collections Aren't Safe

`HashMap`, `ArrayList`, `LinkedList`, and `HashSet` make no thread-safety guarantees. Concurrent modification can:
- Lose entries
- Throw `ConcurrentModificationException` mid-iteration
- Worst case (older `HashMap`): cause an infinite loop on resize because the linked list of a bucket forms a cycle.

You have three choices:

1. **`Collections.synchronizedXxx(map)`** — wraps every method in `synchronized(this)`. Coarse, slow under contention, doesn't help with iterator safety (you must `synchronized(map)` around the whole iteration manually).
2. **`java.util.concurrent` collections** — purpose-built for concurrency.
3. **Immutable copies + atomic reference swap** — for read-heavy, rarely-mutated data.

---

### 💻 ConcurrentHashMap — The Workhorse

```java
ConcurrentHashMap<String, Integer> hits = new ConcurrentHashMap<>();
hits.merge("home", 1, Integer::sum);   // atomic increment
hits.computeIfAbsent("user", k -> loadFromDb(k));   // atomic compute-once
```

Key properties:
- **Read operations never block.** Get is wait-free.
- **Write operations lock only the bucket(s) being touched** (lock striping). Different keys → different locks.
- **Iterators are weakly consistent**: they see a snapshot of state at some point during iteration, never throw `ConcurrentModificationException`, but may or may not reflect modifications made after the iterator was created.
- **No null keys or values** (unlike `HashMap`) — null is reserved as the "absent" sentinel for atomic operations.

Atomic compound methods (`putIfAbsent`, `compute`, `computeIfPresent`, `computeIfAbsent`, `merge`) are the right tool when you'd otherwise write `if (!map.containsKey(k)) map.put(k, v);` — that pattern is broken under concurrency.

---

### 💻 CopyOnWriteArrayList / CopyOnWriteArraySet

Every mutation copies the underlying array. Reads are completely lock-free and iterate a snapshot. Best when:
- Mutations are very rare
- Reads are very frequent
- Iterations are long

Listener lists in event systems are the canonical use case. Don't use it for general-purpose lists — copying on every add is O(n).

---

### 💻 BlockingQueue — The Producer/Consumer Pipeline

```java
BlockingQueue<Job> queue = new LinkedBlockingQueue<>(10_000);

// Producer:
queue.put(job);             // blocks if full
queue.offer(job, 1, SECONDS); // blocks up to 1s, returns false if still full

// Consumer:
Job job = queue.take();     // blocks if empty
Job job = queue.poll(1, SECONDS);  // blocks up to 1s, returns null if still empty
```

Variants:
- `ArrayBlockingQueue` — bounded, array-backed.
- `LinkedBlockingQueue` — optionally bounded, linked-list backed (separate locks for head and tail → higher throughput under contention).
- `PriorityBlockingQueue` — unbounded, ordered by `Comparable` or `Comparator`.
- `SynchronousQueue` — capacity 0; every put **must** be matched by a concurrent take. Used internally by `Executors.newCachedThreadPool`.
- `DelayQueue` — elements aren't available until their delay expires. Foundation for `ScheduledExecutorService`.
- `LinkedTransferQueue` (Java 7) — unbounded, supports `transfer()` which blocks until a consumer takes.

---

## 14.10 The Executor Framework — Thread Pools and `ExecutorService`

### 📖 Definition

`java.util.concurrent.ExecutorService` separates **what** to execute (a task) from **how** it's executed (which thread, when). Internally it manages a **pool** of worker threads that dequeue tasks and run them.

The four basic factory pools (Java 5+):

| Factory | Behavior |
|---|---|
| `Executors.newFixedThreadPool(n)` | `n` workers, unbounded queue. CPU-bound tasks. |
| `Executors.newCachedThreadPool()` | Spawns threads on demand (no queue). Reuses idle threads for 60s, then dies. Many short tasks. |
| `Executors.newSingleThreadExecutor()` | One worker, unbounded queue. Tasks run in submission order. |
| `Executors.newScheduledThreadPool(n)` | Cron-like — `schedule`, `scheduleAtFixedRate`, `scheduleWithFixedDelay`. |

For production code, **prefer `new ThreadPoolExecutor(...)` directly** — the factories hide details (unbounded queues!) that can cause OOM in production.

---

### 💻 Building a Production Pool

```java
ThreadPoolExecutor pool = new ThreadPoolExecutor(
    4,                                              // corePoolSize
    16,                                             // maximumPoolSize
    60, TimeUnit.SECONDS,                           // keep-alive for non-core threads
    new ArrayBlockingQueue<>(1_000),                // bounded queue
    Thread.ofPlatform().name("worker-", 0).factory(),
    new ThreadPoolExecutor.CallerRunsPolicy()       // backpressure when full
);
```

Sizing rules of thumb:
- **CPU-bound work**: `corePoolSize ≈ Runtime.getRuntime().availableProcessors()`
- **I/O-bound work**: higher (threads spend most of their time waiting)
- **Queue size**: bounded! Unbounded means a slow consumer turns into a memory leak.

The four built-in `RejectedExecutionHandler`s for when both pool and queue are full:

| Policy | Effect |
|---|---|
| `AbortPolicy` (default) | Throws `RejectedExecutionException` |
| `CallerRunsPolicy` | Submitter runs the task itself — natural backpressure |
| `DiscardPolicy` | Silently drop |
| `DiscardOldestPolicy` | Drop the oldest queued task, retry submission |

---

### 💡 Always Shut Down

```java
pool.shutdown();                         // accept no new tasks; let queued ones finish
pool.awaitTermination(30, SECONDS);      // wait
if (!pool.isTerminated()) pool.shutdownNow();   // interrupt remaining threads
```

A thread pool keeps non-daemon worker threads alive — your JVM won't exit until you shut it down.

---

## 14.11 `Future` and `CompletableFuture` — Async Programming

### 📖 Definition

`Future<V>` represents a result that **will** be available later. Returned by `ExecutorService.submit()`. Supports `get()` (blocking), `get(timeout)`, `isDone()`, `cancel()`. Limited — can't chain, can't combine, can only block.

`CompletableFuture<V>` (Java 8) extends Future with a fluent, callback-based, combinable API. The Java equivalent of JavaScript's `Promise` or `async/await`.

---

### 💻 CompletableFuture in Practice

```java
CompletableFuture<User>    userF    = supplyAsync(() -> userService.fetch(id));
CompletableFuture<Profile> profileF = userF.thenApply(u -> profileService.load(u));

CompletableFuture<String> nameF = supplyAsync(() -> "Alice");
CompletableFuture<String> greetF = nameF.thenApply(n -> "Hello, " + n);
greetF.thenAccept(System.out::println);   // prints "Hello, Alice"

// Combine two independent calls:
CompletableFuture<User>    u = supplyAsync(() -> fetchUser(1));
CompletableFuture<Account> a = supplyAsync(() -> fetchAccount(1));
CompletableFuture<Summary> s = u.thenCombine(a, Summary::new);

// Race two calls — return whichever resolves first:
CompletableFuture.anyOf(primary, fallback).thenAccept(System.out::println);

// Wait for a batch:
CompletableFuture.allOf(f1, f2, f3).join();

// Error handling:
fetch().exceptionally(ex -> { log.warn("fallback", ex); return DEFAULT; });
fetch().handle((value, ex) -> ex == null ? value : DEFAULT);
```

`...Async` variants (`thenApplyAsync`, `thenComposeAsync`) push the continuation onto an executor — without the suffix, the continuation runs on whichever thread completed the previous stage (often the calling thread, sometimes a ForkJoinPool worker — surprising in synchronous code).

---

## 14.12 Fork/Join Framework and Parallel Streams

### 📖 Definition

`ForkJoinPool` (Java 7) is a special thread pool optimised for **divide-and-conquer** workloads: split a task into smaller subtasks (`fork`), wait for all to finish (`join`), combine. The key innovation is **work-stealing** — idle worker threads steal tasks from the back of busier threads' deques, keeping all cores busy.

The `commonPool` is the JVM-wide default: parallelism = `Runtime.availableProcessors() - 1`. Used by parallel streams and `CompletableFuture` async stages by default.

---

### 💻 Custom RecursiveTask

```java
class SumTask extends RecursiveTask<Long> {
    private final long[] arr; private final int from, to;
    private static final int THRESHOLD = 10_000;

    SumTask(long[] arr, int from, int to) { this.arr = arr; this.from = from; this.to = to; }

    @Override protected Long compute() {
        if (to - from <= THRESHOLD) {
            long s = 0; for (int i = from; i < to; i++) s += arr[i]; return s;
        }
        int mid = (from + to) >>> 1;
        SumTask left  = new SumTask(arr, from, mid);
        SumTask right = new SumTask(arr, mid, to);
        left.fork();                             // schedule left, return immediately
        long rightResult = right.compute();      // do right inline
        long leftResult  = left.join();          // wait for left
        return leftResult + rightResult;
    }
}

long sum = new ForkJoinPool().invoke(new SumTask(arr, 0, arr.length));
```

---

### 💡 Parallel Streams

```java
long sum = IntStream.rangeClosed(1, 1_000_000).parallel().asLongStream().sum();
```

Looks magical — under the hood, it's a `ForkJoinPool.commonPool()` job. Caveats:
- Don't use parallel streams in code holding any lock — work-stealing can pile multiple tasks onto the same thread → deadlock.
- All operations must be **stateless and side-effect-free** — combining ordering across threads is otherwise meaningless.
- For small datasets, the splitting overhead dominates and a sequential stream is faster. Benchmark.

---

## 14.13 Concurrency Bugs — Race, Deadlock, Livelock, Starvation

### 📖 The Four Classic Categories

| Bug | Cause | Detection |
|---|---|---|
| **Race condition** | Two threads access shared state without synchronization; the result depends on timing | Tests that pass alone but fail under load; missing increments; corrupted data structures |
| **Deadlock** | Two+ threads each hold a lock the other needs; everyone waits forever | `jstack` shows "Found one Java-level deadlock"; threads BLOCKED on each other's locks |
| **Livelock** | Threads aren't blocked — they keep responding to each other but make no progress | High CPU, no work output, similar log lines repeating |
| **Starvation** | A thread gets perpetually scheduled out by higher-priority or lock-hogging peers | One worker's queue grows unboundedly while others drain |

---

### 💻 The Classic Deadlock

```java
final Object lockA = new Object();
final Object lockB = new Object();

new Thread(() -> {
    synchronized (lockA) { sleep(100);
        synchronized (lockB) { /* never reached */ }
    }
}).start();

new Thread(() -> {
    synchronized (lockB) { sleep(100);
        synchronized (lockA) { /* never reached */ }
    }
}).start();
```

**Prevention** — always acquire locks in a **canonical order**. If both threads always do `synchronized(lockA) { synchronized(lockB) { ... } }` (or use `tryLock` with timeout and back off on failure), deadlock is impossible.

```java
// Canonical-ordering trick when locks are objects with stable identities:
Object first  = a.hashCode() < b.hashCode() ? a : b;
Object second = a.hashCode() < b.hashCode() ? b : a;
synchronized (first) { synchronized (second) { transfer(a, b); } }
```

---

### 💻 Livelock Example

Two threads each politely back off when they can't get a lock — but they back off in lockstep:

```java
// Both threads run this loop with the same back-off:
while (true) {
    if (a.tryLock()) {
        try { if (b.tryLock()) try { return doWork(); } finally { b.unlock(); }
              else /* back off and retry */ }
        finally { a.unlock(); }
    }
    Thread.sleep(100);   // both threads sleep the same → forever stuck
}
```

Fix: randomise the back-off interval (`ThreadLocalRandom.current().nextInt(...)`) so threads desynchronize.

---

### 🔍 Detecting Deadlocks at Runtime

`ThreadMXBean.findDeadlockedThreads()` returns thread IDs of any threads currently in a deadlock cycle. Wire this into a periodic health check; log + alert if non-empty.

```java
ThreadMXBean mx = ManagementFactory.getThreadMXBean();
long[] deadlocked = mx.findDeadlockedThreads();
if (deadlocked != null) {
    ThreadInfo[] info = mx.getThreadInfo(deadlocked, true, true);
    for (ThreadInfo ti : info) log.error("DEADLOCK: {}", ti);
}
```

---

## 14.14 Virtual Threads — Java 21 (Project Loom)

### 📖 Definition

Before Java 21, every Java thread was an OS thread — a heavy resource (~1 MB of stack, expensive context switches). A reasonable JVM can support thousands but not millions of platform threads.

A **virtual thread** is a lightweight thread implemented and scheduled by the JVM itself, multiplexed onto a small pool of OS-level **carrier threads**. Virtual threads cost ~kilobytes each — the JVM can host **millions** of them.

```java
// One million virtual threads — fine.
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    IntStream.range(0, 1_000_000).forEach(i ->
        executor.submit(() -> { Thread.sleep(1000); return i; })
    );
}   // Try this with 1M platform threads — instant OOM.
```

---

### 💡 Why It Matters

Pre-Loom server architectures had to choose between:
- **Thread-per-request** — clean code, but limited to the OS thread budget (a few thousand requests).
- **Async/reactive** — scales to millions of concurrent operations, but the code is callback hell or `CompletableFuture` chains; debugging stack traces are useless.

Virtual threads let you write **synchronous-looking** code (one thread per request, blocking I/O) that scales like reactive code. The JVM unmounts a virtual thread from its carrier whenever it blocks on I/O / `Thread.sleep` / a `synchronized` lock release / `LockSupport.park` — the carrier is free to run other virtual threads in the meantime.

---

### 🔍 Mounting / Unmounting

```
Carrier thread (OS thread)
  ▼
  Virtual thread A — runs JVM bytecode
  ▼
  A blocks on I/O →
    JVM unmounts A from carrier
    JVM saves A's continuation (its stack frames + local state) on the heap
    Carrier picks up Virtual thread B from the run queue
  ▼
  ...later, I/O completes →
    JVM puts A back in the run queue
    Some carrier eventually picks A up, restores its continuation, resumes
```

---

### ⚠️ Pitfalls

- **`synchronized` blocks pin a virtual thread to its carrier** for the duration of the block. While pinned, the carrier can't run other virtuals — defeating the point. Replace with `ReentrantLock` for high-contention cases.
- **`ThreadLocal`** still works but is per-virtual-thread; with millions of virtual threads, a heavy ThreadLocal becomes a memory hog. Use `ScopedValue` (Java 21 preview) for inheritable, lighter alternatives.
- **CPU-bound work doesn't benefit** — virtual threads help for **I/O-bound** code. Don't replace your CPU-bound `ForkJoinPool` with virtual threads.

---

### 💻 Creating Virtual Threads

```java
// Direct
Thread t = Thread.ofVirtual().name("vt-1").start(() -> doWork());
t.join();

// Via Executor
ExecutorService ex = Executors.newVirtualThreadPerTaskExecutor();
ex.submit(() -> doWork());

// Builder for batches
ThreadFactory factory = Thread.ofVirtual().name("worker-", 0).factory();
ExecutorService pool = Executors.newThreadPerTaskExecutor(factory);
```

---

## 14.15 Common Mistakes — Concurrency

| # | Mistake | Why It's a Bug | Fix |
|---|---|---|---|
| 1 | Calling `run()` instead of `start()` | Runs on the calling thread, not a new one | Always `start()` |
| 2 | `synchronized` on a String / Boolean / boxed Integer | Shared lock with unrelated code; intermittent hangs | Use a private `final Object lock = new Object()` |
| 3 | `if (cond) wait();` | Spurious wakeups | `while (cond) wait();` |
| 4 | Forgetting `volatile` on a stop-flag | JIT hoists the read; thread never sees the update | Mark `volatile`, or use `AtomicBoolean` |
| 5 | Using `HashMap` from multiple threads | Lost entries; in older JDKs, infinite loop on resize | `ConcurrentHashMap` |
| 6 | `synchronized` block with `if (!map.containsKey) map.put` | Compound check-then-act is not atomic | `map.putIfAbsent(...)` or `map.computeIfAbsent(...)` |
| 7 | `Executors.newFixedThreadPool(n)` with no queue limit | Unbounded queue → OOM under load | Use `new ThreadPoolExecutor` with a bounded queue |
| 8 | Forgetting `pool.shutdown()` | JVM never exits (non-daemon worker threads) | Always `shutdown()` in `finally` or via try-with-resources (Java 19+ `ExecutorService` is `AutoCloseable`) |
| 9 | Catching and swallowing `InterruptedException` | Cancellation no longer works | Either rethrow or `Thread.currentThread().interrupt()` to re-set the flag |
| 10 | Acquiring locks in different orders in different code paths | Classic deadlock | Establish a global lock-acquisition order; or use `tryLock` with timeout |
| 11 | Long `synchronized` blocks | Throughput killer | Hold locks only over the absolute minimum critical section |
| 12 | Calling unknown code while holding a lock | Re-entrancy / deadlock if that code locks elsewhere | Release the lock before calling out |

---

## 14.16 Best Practices — Concurrency

1. **Prefer immutable objects.** An immutable object is automatically thread-safe — no synchronization needed. Records (Java 16) make immutability trivial.
2. **Encapsulate mutable state.** Make synchronization an internal detail of a class; never let callers see the lock or expose mutable internals.
3. **Use `java.util.concurrent` first, raw threads / `synchronized` last.** If the answer is a thread pool, a `ConcurrentHashMap`, or a `BlockingQueue`, use those — not hand-rolled locks.
4. **Document thread-safety in the class javadoc.** "thread-safe", "not thread-safe", "thread-confined", "guarded-by `lock`". The next reader of your code will thank you.
5. **Bounded queues + meaningful rejection policy.** Backpressure beats OOM every time.
6. **Always use timeouts on `get`, `tryLock`, `await`, `poll`.** Unbounded blocking is how production hangs are born.
7. **Use named thread factories** so log entries and stack traces tell you which pool a thread came from. `Thread.ofPlatform().name("ingest-", 0).factory()` (Java 21) or a `ThreadFactoryBuilder`.
8. **Don't share `Random` across threads.** Use `ThreadLocalRandom.current()` — internal contention removed.
9. **Test with `-XX:+UseG1GC`, `-Xmx`, real load.** Concurrency bugs almost never appear in single-threaded tests.
10. **For new code targeting Java 21+, default to virtual threads for I/O-bound tasks.** Keep platform threads for CPU-bound work and existing instrumentation that depends on a stable thread identity.

---

## 14.17 Java Evolution — Concurrency Timeline

| Version | Year | Concurrency milestone |
|---|---|---|
| 1.0 | 1996 | `Thread`, `Runnable`, `synchronized`, `wait`/`notify`, `volatile` |
| 1.4 | 2002 | `nio` non-blocking I/O |
| **5** | 2004 | `java.util.concurrent` (Doug Lea's package): Executor framework, `ConcurrentHashMap`, atomics, `Lock`/`Condition`, `BlockingQueue`, `CountDownLatch`, `CyclicBarrier`, `Semaphore`, `Future`, `Callable` |
| **7** | 2011 | Fork/Join framework, `Phaser`, `LinkedTransferQueue`, `ThreadLocalRandom` |
| **8** | 2014 | `CompletableFuture`, parallel streams, `LongAdder` / `LongAccumulator`, `StampedLock` |
| 9 | 2017 | `Flow` API (Reactive Streams), `CompletableFuture` enhancements (`copy`, `orTimeout`, `completeOnTimeout`) |
| 14 | 2020 | NUMA-aware G1, Helpful NPEs |
| **19** | 2022 | Virtual Threads (preview), Structured Concurrency (incubator), Scoped Values (incubator) |
| **21** | 2023 | **Virtual Threads (final)**, `ExecutorService` is `AutoCloseable` (try-with-resources), Sequenced Collections |

If you remember just the inflection points: Java 5 brought the `j.u.c` toolkit, Java 8 brought `CompletableFuture`, Java 21 brought Virtual Threads. Almost everything important happened in those three releases.

---

## 14.18 Interview Q&A — Concurrency

**Q: What's the difference between `Runnable` and `Callable`?**  
A: Both represent a unit of work. `Runnable.run()` returns void and cannot throw checked exceptions; `Callable.call()` returns a value of type `V` and can throw `Exception`. `Runnable` predates Java 5; `Callable` was added with the Executor framework so tasks could return results.

**Q: What does `synchronized` actually protect?**  
A: It guarantees two things on the **same monitor**: (1) mutual exclusion — only one thread executes the protected region at a time; (2) memory visibility — everything written before `monitorexit` is visible to the next thread that does `monitorenter` on that same monitor. Without the second guarantee you could get corruption even on a single CPU.

**Q: What's the difference between `volatile` and `synchronized`?**  
A: `volatile` gives visibility (no thread-local CPU cache for that field) and a happens-before edge from each write to each subsequent read. It does NOT give atomicity of compound operations — `volatile int n; n++;` is still a race. `synchronized` gives both atomicity and visibility. Rule of thumb: `volatile` for a single-variable flag where reads and writes are independent; `synchronized` (or atomics, or `Lock`) when you have compound operations or multiple related fields.

**Q: What is a happens-before relationship?**  
A: A guarantee from the JMM that operation A's effects are visible to operation B. The classic sources: program order within a thread, monitor exit → subsequent monitor enter (same monitor), volatile write → subsequent volatile read (same field), `Thread.start()` → run(), thread end → `join()` return, final field initialization → reads after constructor.

**Q: Why is `wait()` always called inside a `while` loop?**  
A: Spurious wakeups. The JLS allows `wait()` to return without a matching `notify` — historically this was a hardware/OS quirk that the spec preserved for portability. After `wait()` returns you must re-check the condition you were waiting for; if it's not true, wait again.

**Q: When would you choose `ReentrantLock` over `synchronized`?**  
A: When you need a feature `synchronized` doesn't have: try-lock with a timeout, interruptible acquire, fair queueing, or multiple condition variables on the same lock. `synchronized` is simpler and the JVM optimizes it heavily — prefer it unless you need one of the extras. Critically: with `ReentrantLock` you MUST `unlock()` in a `finally` block.

**Q: What's the difference between a fixed thread pool and a cached thread pool?**  
A: Fixed: `n` workers, unbounded `LinkedBlockingQueue` — predictable threading, but a slow consumer turns into a memory leak. Cached: no queue (`SynchronousQueue`), spawns a new thread on every submit if none is idle, kills idle threads after 60s — great for bursty short tasks, dangerous if tasks are long because thread count is unbounded.

**Q: What does `pool.shutdown()` vs `pool.shutdownNow()` do?**  
A: `shutdown()` is a graceful drain — accepts no new tasks, runs everything already queued, then terminates. `shutdownNow()` interrupts running threads and returns the list of tasks that were queued but never started. Pair `shutdown()` with `awaitTermination(timeout)`, fall through to `shutdownNow()` if the timeout passes.

**Q: What is a deadlock and how do you prevent one?**  
A: Two or more threads each hold a lock the other needs, and none can progress. Prevention: acquire locks in a canonical order across the entire codebase; or use `tryLock` with a timeout and back off on failure; or design to need only one lock at a time. Detection at runtime: `ThreadMXBean.findDeadlockedThreads()`.

**Q: What's the ABA problem?**  
A: A CAS-based algorithm reads value A, computes for a while, then CAS-swaps. Between read and CAS another thread changed it to B and back to A. CAS succeeds, but the underlying state actually changed in a way the algorithm didn't expect. Solution: `AtomicStampedReference` adds a version counter — every change bumps the counter, making the intermediate change observable.

**Q: What's the difference between `ConcurrentHashMap` and `Collections.synchronizedMap(new HashMap<>())`?**  
A: `synchronizedMap` wraps every method call in `synchronized(this)` — coarse, slow under contention, and iteration still requires the caller to manually `synchronized(map)` the whole loop. `ConcurrentHashMap` uses fine-grained locking (per-bucket), reads are wait-free, iterators are weakly consistent (no `ConcurrentModificationException`), and it offers atomic compound operations like `computeIfAbsent`, `merge`, `putIfAbsent`. Always prefer `ConcurrentHashMap` for new code.

**Q: What is `CompletableFuture.thenApply` vs `thenApplyAsync`?**  
A: `thenApply(fn)` runs `fn` on whichever thread completed the previous stage — often the calling thread for already-complete futures, sometimes a `ForkJoinPool.commonPool()` worker. `thenApplyAsync(fn)` always submits `fn` to an executor (the common pool by default, or whatever you pass as the second argument). Use the async variant when the continuation is heavy or you want to control which pool runs it.

**Q: How does `ForkJoinPool` work-stealing differ from a regular thread pool?**  
A: A regular pool has a single shared task queue — under contention all workers fight for the same lock. ForkJoinPool gives each worker its own deque; workers push their own subtasks to the head and pop from the head (LIFO, locality-friendly). Idle workers steal from the **tail** of busier workers' deques. This minimises contention and keeps cores busy on uneven workloads — the recursive divide-and-conquer pattern.

**Q: What is a virtual thread and when should I use it?**  
A: A JVM-managed lightweight thread, multiplexed onto a small pool of OS-level carrier threads. Costs kilobytes vs megabytes per platform thread, so the JVM can host millions of them. Use for I/O-bound work where you'd otherwise need async/reactive code — virtual threads let you write synchronous-looking code that scales to massive concurrency. Don't use for CPU-bound work (no benefit) and beware `synchronized` blocks (they pin the virtual thread to its carrier).

**Q: Why shouldn't you swallow `InterruptedException`?**  
A: It is the cooperative cancellation signal — your caller asked you to stop. If you catch it and do nothing, the thread keeps running and the cancellation is lost. Either propagate (`throw e;` if you can declare it) or restore the interrupt flag so callers further up still see it: `Thread.currentThread().interrupt();`.

**Q: What is the difference between `LongAdder` and `AtomicLong`?**  
A: Both atomically increment a counter. `AtomicLong` uses a single CAS — under high write contention every increment retries and threads bounce a single cache line between cores (false sharing). `LongAdder` keeps an internal array of cells; each thread updates its own cell with its own CAS; readers `sum()` over all cells. Faster writes under contention, slightly slower reads. Use `LongAdder` for hot counters; `AtomicLong` for low-contention or when you need exact intermediate reads.

**Q: How do you safely publish an object to other threads?**  
A: Establish a happens-before edge between the publishing write and the consuming read. Five common ways: (1) initialize in a static initializer (class init is thread-safe), (2) store in a `volatile` field, (3) store in an `AtomicReference`, (4) store in a `final` field of a properly constructed object, (5) store in a field guarded by a lock that the consumer also acquires. Without one of these, the consumer can see a partially-constructed object.
