```
______    _                          _   _         ______ 
\ \ \ \  | | ___ __ _   _ _ __   ___| |_(_) ___   / / / / 
 \ \ \ \ | |/ / '__| | | | '_ \ / _ \ __| |/ __| / / / /  
 / / / / |   <| |  | |_| | | | |  __/ |_| | (__  \ \ \ \  
/_/_/_/  |_|\_\_|   \__, |_| |_|\___|\__|_|\___|  \_\_\_\ 
                    |___/
```
# 🚀 Welcome to Krynetic Database

### One database. Many protocols. Endless possibilities.

**No more tables. No more relations. No more indexes — just data.**

**Krynetic** is a high-performance, reactive, multi-protocol database engine built with C# and .NET.

We believe working with data should be simpler. You shouldn't need a collection of databases, message brokers, API gateways, and background services just to store information, process it, and react to changes.

**Krynetic** takes a different approach: **one unified data space, accessible through the protocols you already know and use.**

🌐 [Website](https://krynetic.com) · 📖 [Documentation](https://github.com/Krynetic/Database-Documentation) · 📦 [Downloads](https://github.com/Krynetic/Database-Releases)

---

### 👋 Hello, Developer!

Welcome! We're glad you found us.

**Krynetic** started as a personal experiment to solve a real problem. Over time, it grew into something much bigger: an attempt to rethink what a database can actually do.

Most databases are great at storing data, but the moment you need to do something *with* that data, things get complicated. Suddenly, you need additional services, custom APIs, synchronization mechanisms, and a whole lot of glue code.

**We wanted something different.**

A database that doesn't just store values, but understands relationships between them, computes results, notifies clients of changes, and speaks multiple protocols without requiring an entire infrastructure around it.

That's what we're building with **Krynetic**.

Whether you're building IoT applications, backend services, automation systems, or simply experimenting with something new, we hope **Krynetic** gives you a few interesting possibilities to explore.

### 🧠 Core Vision

At the heart of **Krynetic** is the **Unified Data Object Space (UDOS)** — a hierarchical, path-addressed data model where everything lives in one shared space.

Instead of organizing everything into tables and relationships, **Krynetic** lets you work directly with your data through paths.

```text
/
├── Users/
│   ├── Alice/
│   │   ├── Name: "Alice"
│   │   └── Online: true
│   └── Bob/
│       └── Name: "Bob"
├── Sensors/
│   └── Temperature: 21.5
└── Statistics/
    └── Visitors: 1042
```

Simple enough, right?

Now imagine accessing this same data through GraphQL, MQTT, gRPC, Redis, or MongoDB — simultaneously.

Or attaching an expression that automatically recalculates whenever its dependencies change.

Or subscribing to a value and receiving updates regardless of which protocol modified it.

**That's the idea behind Krynetic.**

Our core principles are:

- **One unified data space** — No separate data stores for different protocols.
- **Reactive by nature** — Changes propagate automatically to interested subscribers.
- **Data that computes** — Built-in expressions, functions, and dependency tracking.
- **Protocol freedom** — Use familiar protocols without duplicating your data.
- **Performance first** — Built with modern C# and .NET, with a focus on CPU efficiency and memory usage.
- **Extensibility** — A modular architecture designed to grow with your needs.

We want developers to spend less time connecting infrastructure and more time building things.

---

### 📦 Features at a Glance

**Krynetic** is more than a key-value store.  
Here's some of what we've been working on:

### 🔄 One Store, Many Protocols

**Krynetic** can expose the same underlying data through multiple interfaces running in one process.

| Category | Protocols |
|---|---|
| APIs | HTTP / REST, GraphQL, gRPC, OData |
| Databases | MongoDB, PostgreSQL / SQL, Redis, CouchDB, Couchbase |
| Messaging | MQTT, AMQP / RabbitMQ, Socket.IO |
| File access | S3, FTP, SSH / SFTP, Virtual Disk |
| Enterprise | WCF / SOAP, OIDC |
| Semantic data | SPARQL |

Not every protocol implementation has complete compatibility with its corresponding ecosystem yet, but we're continuously expanding them.

You can explore the individual implementations in our [protocol documentation](https://github.com/Krynetic/Database-Documentation/tree/main/Servers).

### ⚡ Reactive Data & Subscriptions

One of our favorite features is that **Krynetic** doesn't need to be told how to synchronize data between its interfaces.

Write a value through GraphQL, and an MQTT subscriber can receive the update.

Modify it through another supported protocol, and connected GraphQL or gRPC clients can react.

All interfaces operate on the same data store.

**No custom synchronization layer. No unnecessary duplication.**

### 🧮 Computed Values & Expressions

Data doesn't always have to be static.

**Krynetic** includes an expression engine that can calculate values directly inside the database.

```text
/Order/Price             = 9.5
/Order/Quantity          = 4
/Order/Total.expression  = Price * Quantity

/Order/Total             = 38
```

Change the quantity, and the total is automatically recalculated.

**Krynetic** tracks which values an expression depends on, allowing changes to propagate through other expressions and subscriptions.

You can also use built-in functions, reference other paths, and combine expressions to create more advanced behavior.

[Explore the expression engine](https://github.com/Krynetic/Database-Documentation/tree/main/Syntax)

### 🛠️ Built-In Operations & Functions

Why fetch a value, modify it in your application, and write it back when the database can handle the operation directly?

**Krynetic** supports server-side operations such as incrementing counters, appending data, toggling values, and evaluating expressions.

It also includes a growing collection of functions for mathematics, strings, dates, cryptography, encoding, networking, and much more.

[Explore the function reference](https://github.com/Krynetic/Database-Documentation/tree/main/Functions)

### ⏰ Automation & Handlers

**Krynetic** can do more than respond to requests.

Through its handler system, you can define resources that perform tasks such as scheduled updates and interactions with external services.

Combined with expressions and subscriptions, this makes it possible to build reactive workflows without always needing a separate application to coordinate them.

### 💾 Memory, Persistence & Observability

We've put considerable effort into making Krynetic practical to run and interesting to optimize.

Some of the capabilities include:

- In-memory storage and disk-backed persistence.
- Docker and Kubernetes deployment.
- OpenTelemetry traces and metrics.
- Interactive shell and command-line tooling.
- Built-in performance instrumentation.
- Modular server and plugin architecture.

Performance is an ongoing focus, and we're constantly experimenting with ways to reduce allocations, optimize data access, and improve throughput.

---

### 🔥 Why Krynetic?

Because we think databases can do more.

We aren't trying to create another traditional database with a different query language. We're exploring what happens when storage, computation, communication, and reactivity become parts of the same engine.

**A few things we particularly like about Krynetic:**

- 💻 **Built in C# and .NET** — Taking advantage of the performance and capabilities of a modern runtime.
- 🧩 **One engine, many interfaces** — Choose the protocols that fit your application.
- ⚡ **Reactive by design** — Subscribe to changes without building a separate event infrastructure.
- 🧠 **Programmable data** — Values can depend on and automatically react to other values.
- 🔧 **Extensible architecture** — New functions, plugins, and integrations can extend the engine.
- 📦 **Less infrastructure** — Combine capabilities that would otherwise require several services.

We're also developers ourselves, and we know that what looks elegant on paper doesn't always translate into something enjoyable to work with.

That's why we care about the little things too: sensible APIs, useful diagnostics, understandable syntax, and making common operations straightforward.

**Krynetic is still evolving, and there's a lot more we want to explore.**

---

### 🚀 Give It a Try

The easiest way to experiment with Krynetic is through Docker.

```bash
docker run --rm -it \
  -p 8085:8085 \
  -p 1883:1883 \
  ghcr.io/krynetic/database-releases:latest \
  --server GraphQL \
  --server MQTT
```

This starts GraphQL and MQTT, both connected to the same data store.

Open **http://localhost:8085** to access the GraphQL interface.

Write something:

```graphql
mutation {
  set(key: "/Hello", value: "Hello from Krynetic!")
}
```

Read it back:

```graphql
query {
  get(key: "/Hello")
}
```

Or subscribe to the same value over MQTT:

```bash
mosquitto_sub -h localhost -p 1883 -t '/Hello' -v
```

Now modify `/Hello` through GraphQL and watch the MQTT subscriber receive the change.

It's a small example, but it demonstrates one of the ideas we're most excited about.

For persistent storage and additional deployment options, see our [Getting Started guide](https://github.com/Krynetic/Database-Documentation/tree/main/Getting-Started).

---

### Foundation

**The idea started with a practical need**: sending data from **Tibber** into a local **MQTT** broker, then forwarding it to **Homey Smart Home**. No MQTT server could process or compute incoming values, and writing a separate app just to handle calculations felt unnecessary. That gap became the foundation of **Krynetic**.

---

### 📖 Want to Explore More?

We've been expanding our documentation to cover the different parts of **Krynetic**, from the fundamentals to more advanced functionality.

| Interested in... | Start here |
|---|---|
| Getting Krynetic running | [Getting Started](https://github.com/Krynetic/Database-Documentation/tree/main/Getting-Started) |
| Understanding the data model | [Core Concepts](https://github.com/Krynetic/Database-Documentation/tree/main/Concepts) |
| Exploring supported protocols | [Servers](https://github.com/Krynetic/Database-Documentation/tree/main/Servers) |
| Writing expressions | [Expression Syntax](https://github.com/Krynetic/Database-Documentation/tree/main/Syntax) |
| Built-in functions | [Functions](https://github.com/Krynetic/Database-Documentation/tree/main/Functions) |
| Scheduling and automation | [Handlers](https://github.com/Krynetic/Database-Documentation/tree/main/Handlers) |
| Deployment and configuration | [Guides](https://github.com/Krynetic/Database-Documentation/tree/main/Guides) |
| Performance measurements | [Benchmarks](https://github.com/Krynetic/Database-Documentation/blob/main/Benchmarks.md) |

---

### 🌟 Get Involved

**Krynetic** is an ambitious project, and there's always something that can be improved, optimized, or explored.

Whether you're interested in databases, networking, compilers, storage engines, or just enjoy tinkering with interesting technology, we'd love to hear what you think.

We love:

- ⭐ Stars
- 🐞 Issues
- 🔧 PRs
- 🧪 Feedback

Found a bug? Let us know.

Have an idea for improving a protocol implementation or making something faster? We'd love to discuss it.

Built something interesting with **Krynetic**? We'd be happy to hear about it.

Even just trying it out and sharing your experience helps us understand what works and what needs attention.

---

### Thanks for Stopping By!

**Krynetic** began with a simple problem and a question: *could we do this differently?*

We're still asking that question, experimenting, improving, and discovering new possibilities along the way.

If you're curious about where this can go, you're more than welcome to follow along.

**Happy coding!**

**The Krynetic Team**

[Website](https://krynetic.com) · [Documentation](https://github.com/Krynetic/Database-Documentation) · [Releases](https://github.com/Krynetic/Database-Releases)
