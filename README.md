# Domain-Oriented Framework (DOF)

**A design specification for an architecture-governance framework for Unity applications.**

> **Status:** Experiment. This is a written architecture exploration kept for reference; it is not planned for implementation.

---

## What it is

DOF is not a conventional dependency injection container. It describes a declarative model for defining an application's topology — domains, dependency relationships, object lifecycles and communication boundaries — and resolving all of it **at compile time**.

Business logic stays as ordinary C# classes. The application's composition is declared in a fluent C# API, consumed by a Roslyn source generator that emits strongly typed factories, runs structural validation and produces static bootstrap code. No reflection-based resolution or runtime graph assembly is involved.

Key properties the design optimises for:

- **Deterministic execution** — topology is immutable at runtime; services cannot be registered after compilation.
- **Compile-time verification** — domain hierarchy, service bindings, ownership and event permissions are validated before the application runs.
- **Explicit ownership** — domains form a hierarchy of bounded execution contexts; children can override inherited services without mutating ancestors or siblings.
- **AOT / IL2CPP friendliness** — no dynamic extension model, no reflection injection.

---

## Core concepts

| Concept | Summary |
|---|---|
| **Domains** | Hierarchical bounded execution contexts, each with its own dependency graph, lifecycles and communication boundaries. Domains can be pooled and recycled for short-lived gameplay contexts. |
| **Compile-time topology** | The fluent topology declaration is processed by a Roslyn source generator that emits typed factories and a static bootstrap; the fluent calls never execute as written at runtime. |
| **Services** | `.Service<TContract, TImpl>()` registrations inherited down the domain tree, overridable with `.OverrideService<...>()`, optionally encapsulated with `isPrivate: true`. |
| **Ownership** | `.Owns<T>()` (C#-instantiated objects) and `.OwnsPrefab("path")` (Unity prefab assets) declare entities owned exclusively by a domain; ownership is not inherited by children. |
| **Events** | `.Event<TSignal>()` declares which C# signal types a domain is allowed to publish. |
| **Lifecycle stages** | Compile-time, editor-time, build-time and execution phases with distinct responsibilities. |
| **Restrictions** | No runtime service registration, no dynamic graph mutation, no reflection-based injection; Roslyn analyzers enforce local access rules around generated factories, `[Inject]` methods and framework APIs. |

### Fluent API at a glance

```csharp
public sealed class AppTopology : TopologyDefinition
{
    protected override void Configure(ITopologyBuilder root)
    {
        // Root domain: framework-managed root topology and global infrastructure services
        root.Service<IAudioService, CoreAudioService>();

        // Child domain: gameplay scope with a local service override
        root.Domain("gameplay", gameplay => gameplay
            .OverrideService<IAudioService, GameplayAudioService>()
            .Event<DamageEvent>()
            .Event<PlayerDiedEvent>()
            .Owns<PlayerController>()
            .OwnsPrefab("Gameplay/Units/Player")

            // Nested domain: scoped strictly within gameplay
            .Domain("combat", combat => combat
                .Service<IHitResolutionService, HitResolutionService>()
                .Event<CriticalHitEvent>()
                .Owns<ProjectilePool>()
                .OwnsPrefab("Gameplay/VFX/HitImpact")));
    }
}
```

---

## Documents

| Document | Contents |
|---|---|
| [Domain Oriented Framework.md](./Domain%20Oriented%20Framework.md) | The core specification: execution stages, domains, fluent API, dependency graph generation, analyzer scope, framework architecture, object lifecycle, domain pooling and developer restrictions. |
| [Future Work.md](./Future%20Work.md) | Open design questions and candidate directions: domain lifecycle identifiers, multiplayer state synchronisation, pooling granularity for short-lived entities, structural variants, fluent API modularity, verification integrity and obfuscation resilience. |
| [Resolved Architectural Rationale.md](./Resolved%20Architectural%20Rationale.md) | Accepted decisions and their rationale: excluding native plugin/dynamic extension layers (IL2CPP and determinism), inherited service encapsulation, prefab path discriminators, and the boundary for dynamically loaded content. |

---

## Scope and status

This is an **experiment**: a written architecture exploration that will not be implemented in the foreseeable future. ECS is simply simpler and better suited for this problem. The documents are kept as a record of the trade-offs and unresolved questions (see *Future Work*) rather than as a plan for finished software.
