**LeafConfig** is a type-safe, annotation-driven YAML configuration library for
Paper plugins. You describe the configuration as an ordinary Java class; LeafConfig
generates the file, merges new keys into existing files without touching what
administrators wrote, validates everything before it becomes visible, and reloads
transactionally.

This wiki describes **version 0.3.1**.

## What you get

- **Plain Java model.** Private instance fields with initializers are the
  defaults. Annotations adjust behaviour; they do not opt fields in.
- **Non-destructive updates.** New keys are inserted next to their neighbours with
  their comments. Existing values, unknown keys, comments, key order and quoting
  are preserved.
- **Validation before publication.** `@Range`, `@Pattern`, `@NotBlank`,
  `@Required` and programmatic validators run before a snapshot is published.
  Every independent problem is reported at once, with path and line.
- **Transactional reload.** A failed reload changes neither the file nor the
  active snapshot.
- **Schema migrations.** Versioned files, sequential migration steps, in-place
  renames, backups and a dry run with a diff.
- **Paper-first.** Adapters for Adventure `Component` (MiniMessage), `Material`,
  `Sound`, `Particle` and `NamespacedKey`.

## Requirements

| | |
|---|---|
| Java | 21 |
| Paper | 1.21.x; built and smoke-tested against 1.21.11 |
| Artifacts | Maven Central, group `io.github.itzhiti` |

`leafconfig-api` and `leafconfig-yaml` contain no Paper or Bukkit classes and work
in plain Java applications too.

## Pages

1. [Installation](Installation): dependency snippets and how the library reaches
   the server.
2. [Quick Start](Quick-Start): first configuration class, loading, generated
   file.
3. [Configuration Model](Configuration-Model): which fields are persisted, key
   names, nesting, several files per class.
4. [Annotations](Annotations): every annotation and programmatic validators.
5. [Supported Types](Supported-Types): built-in and Paper types, limits.
6. [Loading and Reloading](Loading-and-Reloading): handles, reload semantics,
   listeners, threading.
7. [Diagnostics](Diagnostics): error format, all diagnostic codes, `@Secret`.
8. [YAML Preservation](YAML-Preservation): exactly what is kept and what is not.
9. [Migrations](Migrations): versioning, migration steps, renames, backups, dry
   run.
10. [Custom Adapters](Custom-Adapters): your own types.
11. [Paper Integration](Paper-Integration): `LeafConfig.forPlugin`, adapters,
    compatibility.
12. [Troubleshooting](Troubleshooting): known problems and their causes.

## Status

LeafConfig is **pre-1.0**. Public API, diagnostic codes and serialized defaults
may still change before 1.0.0; every breaking change is listed in the
[changelog](https://github.com/itzHiti/LeafConfig/blob/main/CHANGELOG.md).
