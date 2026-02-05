## 🎯 What Is This?

This wiki documents my **entire journey** learning Rust by building a real CLI task manager from scratch. Every concept, mistake, and "aha!" moment is captured here.

**What makes this different:**
- 📚 **Deep learning content** - Not just what changed, but WHY and HOW
- 🎓 **Progressive difficulty** - Follow along from beginner to advanced
- 🔍 **Real examples** - Every concept shown with actual code from the project
- 🧠 **Multiple paths** - Learn chronologically OR by topic

---

## 🚀 Quick Start

### New to Rust?
1. [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) - Install Rust and run the project
2. [[Timeline](https://claude.ai/chat/Timeline)](Timeline) - See the full learning journey
3. [[v0.1.0 - Basic CLI](https://claude.ai/chat/v0.1.0-Basic-CLI)](v0.1.0-Basic-CLI) - Start with the first version

### Want specific knowledge?
- [[Concepts Index](https://claude.ai/chat/Concepts)](Concepts) - Error handling, ownership, iterators, etc.
- [[Patterns Index](https://claude.ai/chat/Patterns)](Patterns) - Reusable solutions to common problems
- [[v1.6.0 - Clap Mastery](https://claude.ai/chat/v1.6.0-Clap-Mastery)](v1.6.0-Clap-Mastery) - Latest: Professional CLI framework

### Building your own CLI?
- [[Learning Journey](https://claude.ai/chat/Learning-Journey)](Learning-Journey) - Follow my complete path
- [[Design Decisions](https://claude.ai/chat/Design-Decisions)](Design-Decisions) - Why I made certain choices
- [[Best Practices](https://claude.ai/chat/Best-Practices)](Best-Practices) - What worked and what didn't

---

## 📊 Project Stats

- **Versions**: 16 (v0.1.0 → v1.6.0)
- **Duration**: ~9 weeks
- **Lines of Code**: 80 → 600+ (through refactoring!)
- **Concepts Mastered**: 50+
- **Major Refactors**: 3

---

## 🗺️ Navigation Paths

### Path 1: Chronological Learning (Beginner)
Follow my learning journey step by step:

1. [[Timeline](https://claude.ai/chat/Timeline)](Timeline) - Visual overview of all versions
2. [[v0.1.0 - Basic CLI](https://claude.ai/chat/v0.1.0-Basic-CLI)](v0.1.0-Basic-CLI) - File I/O and pattern matching
3. [[v0.2.0 - Done Command](https://claude.ai/chat/v0.2.0-Done-Command)](v0.2.0-Done-Command) - Iterators and String vs &str
4. [[v0.4.0 - JSON Storage](https://claude.ai/chat/v0.4.0-JSON-Storage)](v0.4.0-JSON-Storage) - Serde and serialization
5. [[v1.0.0 - Refactor](https://claude.ai/chat/v1.0.0-Refactor)](v1.0.0-Refactor) - Module system
6. [[v1.6.0 - Clap Mastery](https://claude.ai/chat/v1.6.0-Clap-Mastery)](v1.6.0-Clap-Mastery) - Professional CLI

**Best for**: Understanding how concepts build on each other

---

### Path 2: By Concept (Reference)
Jump directly to what you need:

**Fundamentals**
- [The `?` Operator](Question-Mark-Operator)
- [[String vs &str](https://claude.ai/chat/String-vs-Str)](String-vs-Str)
- [[Pattern Matching](https://claude.ai/chat/Pattern-Matching)](Pattern-Matching)

**Error Handling**
- [[Result Type](https://claude.ai/chat/Result-Type)](Result-Type)
- [[Custom Errors](https://claude.ai/chat/Custom-Errors)](Custom-Errors)
- [[Error Context](https://claude.ai/chat/Error-Context)](Error-Context)

**Collections**
- [[Vec Operations](https://claude.ai/chat/Vec-Operations)](Vec-Operations)
- [[Iterators](https://claude.ai/chat/Iterators-Deep-Dive)](Iterators-Deep-Dive)
- [[HashMap Usage](https://claude.ai/chat/HashMap-Usage)](HashMap-Usage)

[[→ See all concepts](https://claude.ai/chat/Concepts)](Concepts)

**Best for**: Quick reference or deepening specific knowledge

---

### Path 3: By Pattern (Practical)
Reusable solutions to common problems:

- [[Map-Collect Pattern](https://claude.ai/chat/Map-Collect-Pattern)](Map-Collect-Pattern) - Transform collections
- [[Newtype Pattern](https://claude.ai/chat/Newtype-Pattern)](Newtype-Pattern) - Type-safe IDs
- [[Builder Pattern](https://claude.ai/chat/Builder-Pattern)](Builder-Pattern) - Complex object construction
- [[Early Return Pattern](https://claude.ai/chat/Early-Return-Pattern)](Early-Return-Pattern) - Validation

[[→ See all patterns](https://claude.ai/chat/Patterns)](Patterns)

**Best for**: Applying patterns while coding

---

### Path 4: Feature Evolution
See how features grew from simple to sophisticated:

- [[Storage Evolution](https://claude.ai/chat/Storage-Evolution)](Storage-Evolution) - txt → JSON → modular
- [[CLI Framework Migration](https://claude.ai/chat/CLI-Framework-Migration)](CLI-Framework-Migration) - Manual → Clap
- [[Task Metadata Journey](https://claude.ai/chat/Task-Metadata-Journey)](Task-Metadata-Journey) - Simple → rich data

[[→ See all features](https://claude.ai/chat/Features)](Features)

**Best for**: Understanding design evolution

---

## 🎓 Learning Resources

### Core Pages
- [[Learning Journey](https://claude.ai/chat/Learning-Journey)](Learning-Journey) - Complete overview of my path
- [[Timeline](https://claude.ai/chat/Timeline)](Timeline) - Visual progression through versions
- [[Design Decisions](https://claude.ai/chat/Design-Decisions)](Design-Decisions) - Why I made certain choices

### Concepts
- [[Concepts Index](https://claude.ai/chat/Concepts)](Concepts) - ~50 Rust concepts explained
- Organized by: Error Handling, Ownership, Collections, Traits, etc.

### Patterns
- [[Patterns Index](https://claude.ai/chat/Patterns)](Patterns) - ~10 reusable patterns
- When to use, how to recognize, real examples

### Meta-Learning
- [[What I Learned](https://claude.ai/chat/What-I-Learned)](What-I-Learned) - Key takeaways
- [[Mistakes Made](https://claude.ai/chat/Mistakes-Made)](Mistakes-Made) - And how I fixed them
- [[Best Practices](https://claude.ai/chat/Best-Practices)](Best-Practices) - Patterns that emerged

---

## 📈 Version Highlights

| Version | Milestone | Key Concepts |
|---------|-----------|--------------|
| [[v0.1.0](https://claude.ai/chat/v0.1.0-Basic-CLI)](v0.1.0-Basic-CLI) | First CLI | `?` operator, OpenOptions, match |
| [[v0.4.0](https://claude.ai/chat/v0.4.0-JSON-Storage)](v0.4.0-JSON-Storage) | JSON storage | Serde, derive macros, serialization |
| [[v1.0.0](https://claude.ai/chat/v1.0.0-Refactor)](v1.0.0-Refactor) | Modularity | Module system, separation of concerns |
| [[v1.6.0](https://claude.ai/chat/v1.6.0-Clap-Mastery)](v1.6.0-Clap-Mastery) | Professional CLI | Clap, derive macros, type-safe args |

[[→ See all versions](https://claude.ai/chat/By-Version)](By-Version)

---

## 💡 Why This Wiki Exists

**For me**: Writing things down crystallized my understanding 10x more than just coding

**For you**: Learn from my journey - see the progression, avoid my mistakes, understand the WHY

**For Rust**: Show that Rust is learnable - even the borrow checker becomes your friend!

---

## 🔗 External Links

- [[GitHub Repository](https://github.com/joaofelipegalvao/todo-cli)](https://github.com/joaofelipegalvao/todo-cli)
- [[User Guide](https://github.com/joaofelipegalvao/todo-cli/blob/main/docs/GUIDE.md)](https://github.com/joaofelipegalvao/todo-cli/blob/main/docs/GUIDE.md) - How to use the CLI
- [[CHANGELOG](https://github.com/joaofelipegalvao/todo-cli/blob/main/CHANGELOG.md)](https://github.com/joaofelipegalvao/todo-cli/blob/main/CHANGELOG.md) - Version history
- [[README](https://github.com/joaofelipegalvao/todo-cli/blob/main/README.md)](https://github.com/joaofelipegalvao/todo-cli/blob/main/README.md) - Project overview

---

## 🎯 Where to Start?

**I'm new to Rust**  
→ [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) → [[Timeline](https://claude.ai/chat/Timeline)](Timeline) → [[v0.1.0](https://claude.ai/chat/v0.1.0-Basic-CLI)](v0.1.0-Basic-CLI)

**I know Rust basics**  
→ [[Learning Journey](https://claude.ai/chat/Learning-Journey)](Learning-Journey) → [[Concepts](https://claude.ai/chat/Concepts)](Concepts) → [[Patterns](https://claude.ai/chat/Patterns)](Patterns)

**I'm building a CLI**  
→ [[v1.6.0 Clap](https://claude.ai/chat/v1.6.0-Clap-Mastery)](v1.6.0-Clap-Mastery) → [[Design Decisions](https://claude.ai/chat/Design-Decisions)](Design-Decisions)

**I want reference material**  
→ [[Concepts Index](https://claude.ai/chat/Concepts)](Concepts) → Search for what you need

---

**Built with ❤️ while learning Rust - Every page represents real understanding gained through practice**