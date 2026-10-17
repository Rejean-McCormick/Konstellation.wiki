# Konstellation — Working Wiki

> **Navigate knowledge in Kristals without changing its meaning.**

Konstellation is an **adaptive, domain-independent knowledge explorer**. It reads surfaces it is authorized to access, applies reader policies, proposes relevant perspectives, and turns results into visual navigation paths. A view displayed in Konstellation **does not add canonical truth** to a Kristal.

## Start here

- **[[Quick Start|Quick-Start]]** — install and launch Konstellation on Windows.
- **[[Select a Kristal|Selecting-a-Kristal]]** — understand the neutral **My Kristals** landing page.
- **[[Explore Knowledge|Exploring-Knowledge]]** — perspectives, Astrolabe, facets, relationships, and projections.
- **[[Example: Kristal Catho|Kristal-Catho]]** — open Catho without moving it.
- **[[Troubleshooting|Troubleshooting]]** — common startup and integration errors.

## How it works

```text
Konstellation.cmd
  → config/local-catalog.json
  → My Kristals (explicit selection)
  → compatible reader and read-time checks
  → Reader Policy / QuerySpec / Lens
  → NavigationPlan → projection → renderer
  → exploration, relationships, and provenance
```

Kristal directories **are not moved**. The local catalog discovers immediate subdirectories containing `kristal.workspace.json`. Opening a Kristal is **not** the same as qualifying or publishing it.

## Project status — October 17, 2026

| Item | Documented status |
| --- | --- |
| Application | `1.0.0-rc.2` in the examined snapshot |
| Neutral landing page and local catalog | Functional prototype in the neutral-selector archive |
| Local Kristal v10 reader | **Experimental**: reads v9 semantic states; optionally supports derived projections |
| Reference Framework | `10.0.0-draft.3.2`, a **proposed standard**, not finalized |
| Manager | Advisory alpha.14 integration / candidate contracts |
| Daat and Interaction Kernel | No changes needed for the local selector |
| Release 1.0 qualification | **Not achieved**: full Windows build and E2E still need qualification |

This wiki describes the **October 16, 2026 Konstellation neutral-selector archive**, not a presumed newer state of a remote repository.

## Browse the guides

| Use | Understand | Develop / operate |
| --- | --- | --- |
| [[Quick Start|Quick-Start]] | [[Architecture|Architecture]] | [[Configuration|Configuration]] |
| [[Select a Kristal|Selecting-a-Kristal]] | [[Contracts and Versions|Contracts-and-Versions]] | [[API|API]] |
| [[Explore|Exploring-Knowledge]] | [[Manager and Discovery|Manager-and-Discovery]] | [[Develop a Reader|Developing-a-Reader]] |
| [[Catho|Kristal-Catho]] | [[Ecosystem and Responsibilities|Ecosystem-and-Responsibilities]] | [[Testing and Qualification|Testing-and-Qualification]] |
| [[FAQ|FAQ]] | [[Security|Security-and-Privacy]] | [[History|History-and-Migration]] |

Detailed decisions and contracts remain in the repository's `docs/`, `contracts/`, and `server/` folders. This wiki is a **navigation guide**, not a replacement for the authoritative standards or source schemas.
