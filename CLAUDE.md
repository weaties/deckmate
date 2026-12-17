# CLAUDE.md — DeckMate

The project guide for all agents lives in `AGENTS.md` and is imported here:

@AGENTS.md

Everything in `AGENTS.md` applies. This file holds only the Claude-Code-specific parts; keep project conventions in `AGENTS.md`.

---

## Skills (on-demand workflows)

| Skill | Purpose |
|---|---|
| `/tdd-swift` | Red-green-refactor cycle for Swift using XCTest / Swift Testing |
| `/new-screen` | Scaffold a SwiftUI screen: View, ViewModel, preview, and test |
| `/new-kit-module` | Add a new module to `DeckMateKit` (Package.swift product + target + tests) |
| `/api-client` | Generate a Swift client + Codable models from a HelmLog FastAPI route |
| `/architecture` | Codebase comprehension — package map, data flow, complexity hotspots |
| `/domain` | Sailing instrument domain reference — same knowledge base as `/domain` in helmlog |
| `/data-license` | Review changes against the HelmLog data licensing policy |
| `/pr-checklist` | Pre-PR verification: tests, lint, format, Xcode build, docs, risk-tier gates |
| `/spec` | Structured spec (decision table, state diagram, EARS) for complex features |
| `/testflight` | TestFlight distribution workflow — archive, upload, release notes, crew access |

---

## Learning-mode notes (for Claude)

The author is explicitly using this repo to learn native Apple development.
When introducing a Swift / SwiftUI / Xcode concept for the first time:

- Call it out briefly (e.g., "This uses `@Observable` — the Swift 5.9+
  replacement for `ObservableObject` that lets SwiftUI observe any property
  without `@Published`.").
- Relate it to the Python-server equivalent when one exists (FastAPI
  dependency injection ≈ SwiftUI `@Environment`; Pydantic ≈ `Codable`;
  `asyncio.TaskGroup` ≈ `Swift Concurrency TaskGroup`).
- Prefer one-line explanations to paragraphs — enough to unblock, not a
  tutorial dump.
- Don't hide Xcode internals behind an over-clever script. When something
  must touch the Xcode project, explain the file format, the scheme, or the
  build phase being edited.
