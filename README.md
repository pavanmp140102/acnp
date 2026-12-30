# ACNP: Autonomous Campus Navigation Platform

ACNP is an open-source **3D navigation stack** for low-speed autonomous vehicles on private campuses:
hilly roads, multi-level parking and mixed pedestrian traffic, at up to 25 km/h.

It is a complete stack with its own architecture and interfaces, not a configuration of an existing
navigation framework. Individual modules are either written here or adapted from open-source projects.

Development is **simulation first**. The simulator stands in for the sensors and the drive-by-wire
vehicle, behind the same interfaces that real hardware would use.

> **Status:** planning phase. There is no code to build or run yet.

Planning and design documentation is in the [project wiki](https://github.com/pavanmp140102/acnp/wiki).

## Design principles

- **3D throughout:** maps, localization and planning handle slopes and overlapping levels; no flat-world assumption.
- **World-model centric:** perception writes to a semantic world model; planners and applications read from it.
- **Middleware agnostic:** algorithms do not depend on a particular communication framework.
- **Interface first:** contracts between subsystems are defined before their implementations.
- **Separate vehicle control:** the stack reaches the vehicle, real or simulated, only through the vehicle interface.

## Safety

ACNP is research software and has not been validated for use on a real vehicle.

## License

[Apache-2.0](LICENSE)
