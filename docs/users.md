# Who uses Sub0

Dependencies point one way: projects depend on Sub0; Sub0 depends on none of them. This page only
*lists* users. Each user's architecture is documented in its own repository.

```mermaid
flowchart BT
  subgraph sub0["Sub0 libraries"]
    Pub[Sub0Pub]
    Log[Sub0Log]
    Pipe[Sub0Pipeline]
    ECS[Sub0ECS]
    Hex[Sub0HexGrid]
    Mem[Sub0MemPage]
    Cache[Sub0TieredCache]
    Dsp["Sub0Dsp (planned)"]
    Phys[Sub0Physics]
    Math[Sub0Math]
    Plat[Sub0Platform]
    Perf[Sub0Perf]
    Fab[Sub0Fabric]
    Canvas[Sub0Canvas]
  end

  Squad[Sub0Squad]

  Llm[Sub0Llm]
  Crucible["Crucible<br/>(game, the forge)"]

  subgraph kismo["KismoTech"]
    Core[KismoCore]
    Engine[KismoEngine]
    Fw["Kismo firmware runtime"]
    Pouncer[Pouncer]
    BikeDyn["Bike dynamics<br/>(private)"]
    PF[PhantomFlow]
  end

  Mem --> Llm
  Cache --> Llm
  Pub --> Crucible
  Log --> Crucible
  Pipe --> Crucible
  ECS --> Crucible
  Hex --> Crucible
  Pub --> Pouncer
  Log --> Pouncer
  Pipe --> Pouncer
  Pub -.-> Core
  Log -.-> Core
  ECS -.-> Engine
  Pipe -.-> Engine
  Core -.-> Engine
  Core -.-> Fw
  Dsp -.-> Fw
  Fw -.-> Pouncer
  Fw -.-> PF
  Engine -.-> PF
  Engine -.-> Crucible
  Math --> Phys
  Plat --> Perf
  Plat --> Fab
  Plat --> Canvas
  Plat --> Squad
  Perf --> Fab
  Perf --> Canvas
  Perf --> Squad
  Perf --> Phys
  Fab --> Canvas
  Canvas --> Squad
  Pub --> Squad
  Pipe --> Squad
  Phys --> BikeDyn
  Math -.-> Engine
  Math -.-> Crucible
  BikeDyn -.-> PF
```

Solid arrows are current, pinned use; dashed arrows are planned. Read each arrow as "is used by".

| User | Uses | Where to read more |
|---|---|---|
| [Crucible](https://github.com/CraigHutchinson/Crucible) | Pub, Log, Pipeline, ECS, HexGrid | Its [reuse catalog](https://github.com/CraigHutchinson/Crucible/blob/main/docs/reuse/README.md) and [Sub0 roadmap](https://github.com/CraigHutchinson/Crucible/blob/main/docs/reuse/sub0-roadmap.md) |
| [Sub0Llm](https://github.com/CraigHutchinson/Sub0Llm) | MemPage, TieredCache | Its storage stack plan |
| [Sub0Squad](https://github.com/CraigHutchinson/Sub0Squad) | Canvas, Platform, Pub, Pipeline, Perf | Its [README](https://github.com/CraigHutchinson/Sub0Squad#readme) |
| Pouncer ([pouncer.uk](https://pouncer.uk)) | Pub, Log, Pipeline | A KismoTech product |
| A private bike-dynamics consumer (KismoTech) | Physics | [KismoTech docs](https://github.com/KismoTech/.github/blob/main/docs/repositories.md) |
| [KismoCore](https://github.com/KismoTech/KismoCore), [KismoEngine](https://github.com/KismoTech/KismoEngine) | Planned | [KismoTech docs](https://github.com/KismoTech/.github/tree/main/docs) |
| PhantomFlow ([site](https://kismotech.github.io/PhantomFlow.uk/)) | Via the Kismo platform and a private bike-dynamics consumer (planned) | A KismoTech product |

Using a Sub0 library in your project? Open an issue in this repository to be listed.
