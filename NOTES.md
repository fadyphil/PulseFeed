# PulseFeed — Lab Notebook

Learning project: Android runtime mechanics, not a product.
Time-box: 13 working days, Dec 24 2026 → Jan 13 2027.

## Versions pinned (P0)
| Tool | Version |
|---|---|
| Gradle | 9.6.0 |
| AGP | 9.5.3 |
| Kotlin / Compose plugin | 2.5.0 |
| Daemon JDK | 25 |
| compileSdk / targetSdk / minSdk | 37.2 / 37 / 26 |
| Compose BOM | 2026.12.00 (Compose 1.13.1, Material3 1.5.0) |
| core-ktx | 1.20.0 |
| lifecycle | 2.11.1 |
| activity-compose | 1.13.1 |
| navigation-compose | 2.10.2 |
| datastore-preferences | 1.3.0 |
| coroutines | 1.11.0 |
| Turbine | 1.2.1 |

## Decisions
- Nav2 (2.10.2) over Nav3 — matches production codebases and interview questions.
- DataStore over Room — Room adds entities/DAOs/migrations for lessons I already know from MySQL.
- Fake repository over a real backend — keeps effort on runtime mechanics.
- Manual DI container over Hilt — Hilt is a one-day add later.
- minSdk 26 — java.time without desugaring setup.
- One physical phone, no emulator — 14 GB RAM laptop.

## Gotchas hit
- P0: source package `com.example.pulsefeed` vs namespace `com.fady.pulsefeed` → manifest `.MainActivity` resolves against namespace → launch crash.
- P0: "Unresolved reference" on new catalog entries = stale generated accessors from a failed sync, not a TOML error.
- P0: Compose 1.13.1 AAR metadata requires compileSdk 37.1+; `release(37)` alone resolves to 37.0.

## Experiments
| Phase | Predicted | Measured | Wrong about |
|---|---|---|---|
| P2 process death | | | |
| P3 search race | | | |
| P3 error isolation | | | |
| P3 background ticker | | | |
| P4 recomposition | | | |
| P5 WorkManager | | | |

## Final acceptance
- [ ] `am kill` restores query, filter, scroll, bookmarks, note
- [ ] Ticker stops ≤5s after Home; resume shows last value, not Loading
- [ ] Stale search cancelled, newest wins (log proof)
- [ ] Exception isolated; stream survives
- [ ] Snackbar shown once across rotation
- [ ] Header 0 recompositions on scroll; only badge recomposes per tick
- [ ] Release fling: no sustained >16 ms frames
- [ ] Turbine race + recovery tests, 1 Compose UI test, sync survives process death