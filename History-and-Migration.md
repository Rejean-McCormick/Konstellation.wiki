# History, Compatibility, and Cleanup

## Why were there so many launchers?

Several stages accumulated: the Théophile prototype, v6 readers, v9 experiments, the Catho local v10 prototype, improved exploration paths, and finally the neutral selector. There is no requirement to keep all those entry points at the repository root.

## Recommended path

```text
Before: Konstellation_Launcher.cmd / Launch_My_Kristals.cmd /
        Ouvrir_Kristal_Catho_v10.cmd / Ouvrir_Theophile_demo.cmd
After:  Konstellation.cmd → My Kristals → Explorer
```

- Keep a **backup** of historical scripts while testing.
- Tests and corpus-generation utilities belong in `tools/` or `scripts/`, not the everyday navigation path.
- `tools/legacy-root/` in the package may contain historical copies. Do not use it to reactivate older default profiles inadvertently.
- `config/active-reader.json` remains a **legacy direct-reader configuration**, not the source of neutral startup.

## Key fixes from October 16, 2026

1. Kept Catho in its original location.
2. Fixed opening with fresh Discovery (`skippedOversize`).
3. Showed a domain perspective first instead of `V9 state` when a derived projection is declared.
4. Fixed `relation-registry` when the graph has more than 10 types in a domain.
5. Added the `kristal-local-catalog-v10` selector and a single launcher.

These were successive changes: **use a recent full snapshot**, or apply fixes in the documented order. Do not blindly stack older patches onto a newer repository.

See [[Quick Start|Quick-Start]] and [[Testing and Qualification|Testing-and-Qualification]].
