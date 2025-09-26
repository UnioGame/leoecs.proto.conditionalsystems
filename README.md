<p align="center">
    <img src="./logo.png" alt="Logo">
</p>

# Grouping systems into conditionally executed blocks
Support for grouping systems into conditionally executed blocks for LeoECS Proto.

> IMPORTANT! Requires C# 9 (or Unity >= 2021.2).

> IMPORTANT! Depends on: [Leopotam.EcsProto](https://gitverse.ru/leopotam/ecsproto), [Leopotam.EcsProto.QoL](https://gitverse.ru/leopotam/ecsproto-qol).

> IMPORTANT! Use `DEBUG` builds for development and `RELEASE` builds for production: all internal checks/exceptions work only in `DEBUG` builds and are stripped in `RELEASE` builds to maximize performance.

> IMPORTANT! Tested on Unity 2021.3 (does not depend on it) and includes asmdef definitions to compile as separate assemblies and reduce main project recompilation time.


# Social
Official blog: https://leopotam.ru


# Installation


## As a Unity package
Installable as a Unity package via a Git URL in the Package Manager or by editing `Packages/manifest.json` directly:
```
"ru.leopotam.ecsproto.conditionalsystems": "https://gitverse.ru/leopotam/ecsproto.conditionalsystems.git",
```


## As source code
You can clone the repository or download an archive from the releases page.


## Other sources
The official, working version is hosted at [https://gitverse.ru/leopotam/ecsproto.conditionalsystems](https://gitverse.ru/leopotam/ecsproto.conditionalsystems). All other sources (including *nuget*, *npm*, and other repositories) are unofficial clones or third‑party code with unknown content.


# Core types


## Solver
A user class that determines whether a group of systems will execute or not. The class must implement `IConditionalSystemSolver`:
```c#
class SystemGroup1Solver : IConditionalSystemSolver {
    // The method should return permission to execute
    // the block of systems nested in the group.
    public bool Solve () {
        return UnityEngine.Random.Range (1, 100) > 50;
    }
}
```
> IMPORTANT! Injection of aspects, services, and iterators into instance fields via the `[DI]` attribute is supported. To enable injection, explicitly set the flag when initializing `ConditionalSystem`; connecting the `AutoInjectModule` does not affect this process.

## ConditionalSystem
A system that acts as a container like `ProtoSystems` and allows executing or skipping the `IProtoRunSystem` systems that were nested into it:
```c#
class Solver1 : IConditionalSystemSolver {
    // The field will be filled automatically.
    [DI] Aspect1 _aspect1;

    public bool Solve () {
        return true;
    }
}
IProtoSystems systems = new ProtoSystems (new ProtoWorld (new Aspect1 ()));
systems
    .AddSystem (new ConditionalSystem (
        // Provide the solver that will permit
        // execution of nested systems.
        new Solver1 (),
        // Enable auto-injection into the solver and nested systems;
        // otherwise injection won't happen even if the
        // AutoInjectModule is connected.
        true,
        // List the nested systems that will run or not
        // based on the solver's result.
        new Test1System (),
        new Test2System (),
        new Test3System ()
    ))
    .AddSystem (new Test4System ())
    .Init ();
```


# License
This package is released under the MIT-ZARYA license, see [details here](./LICENSE.md).
