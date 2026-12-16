# Domain-Oriented Framework (DOF)

**A design specification exploring a compile-time architecture-governance framework for Unity applications.**

> **Status:** Experiment — a written architecture exploration kept for reference; an implementation stays outside the scope of this repository.

---

## What it is

DOF describes a declarative model for defining an application's topology — domains, dependency relationships, object lifecycles and communication boundaries — and resolving all of it **at compile time**.

Business logic stays as ordinary C# classes. The application's composition is declared in a fluent C# API, consumed by a Roslyn source generator that emits strongly typed factories, runs structural validation and produces static bootstrap code. Resolution happens entirely during compilation: the generator turns the topology declaration into direct, strongly typed call sites, so the running application executes deterministic, generated code.

Key properties the design optimises for:

- **Deterministic execution** — the topology is fixed at compile time and runs as static bootstrap code; services are registered while the application compiles.
- **Compile-time verification** — domain hierarchy, service bindings, ownership and event permissions are validated before the application runs.
- **Explicit ownership** — domains form a hierarchy of bounded execution contexts; children override inherited services locally, leaving ancestor and sibling domains untouched.
- **AOT / IL2CPP friendliness** — the design builds on generated static code and direct constructor/`[Inject]` injection, which keeps it compatible with ahead-of-time compilation and code stripping.

---

## Core concepts

| Concept | Summary |
|---|---|
| **Domains** | Hierarchical bounded execution contexts, each with its own dependency graph, lifecycles and communication boundaries. Domains can be pooled and recycled for short-lived gameplay contexts. |
| **Compile-time topology** | The fluent topology declaration is processed by a Roslyn source generator that emits typed factories and a static bootstrap. The fluent calls act as compile-time declarations, and the generated bootstrap builds the topology at startup. |
| **Services** | `.Service<TContract, TImpl>()` registrations inherited down the domain tree, overridable with `.OverrideService<...>()`, optionally encapsulated with `isPrivate: true`. |
| **Ownership** | `.Owns<T>()` (C#-instantiated objects) and `.OwnsPrefab("path")` (Unity prefab assets) declare entities owned exclusively by a domain, scoped to that domain. |
| **Events** | `.Event<TSignal>()` declares which C# signal types a domain is allowed to publish. |
| **Lifecycle stages** | Compile-time, editor-time, build-time and execution phases with distinct responsibilities. |
| **Compile-time guardrails** | Service registration, dependency bindings and graph topology are all resolved during compilation. Roslyn analyzers enforce local access rules around generated factories, `[Inject]` methods and framework APIs. |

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
| [Resolved Architectural Rationale.md](./Resolved%20Architectural%20Rationale.md) | Accepted decisions and their rationale: keeping native plugins and dynamic extensions at the application level (IL2CPP, determinism), inherited service encapsulation, prefab path discriminators, and the boundary for dynamically loaded content. |

---

## Scope and status

This is an **experiment**: a written architecture exploration kept for reference. ECS is simply simpler and better suited for this problem, so the framework's implementation stays outside the scope of this repository for the foreseeable future. The documents record the trade-offs and unresolved questions (see *Future Work*) as a snapshot of the design work.
