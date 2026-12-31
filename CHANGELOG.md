# Changelog

## [0.7.3](https://github.com/seuros/bandit_machines/compare/bandit_machines/v0.7.2...bandit_machines/v0.7.3) (2026-12-31)


### Bug Fixes

* **deps:** require magnus 0.10 and matryona-machines 0.8 ([50550ce](https://github.com/seuros/bandit_machines/commit/50550ce3f4c0a7bbc0c2928733c904d4bea178f5))

## [0.7.2](https://github.com/seuros/bandit_machines/compare/bandit_machines/v0.7.1...bandit_machines/v0.7.2) (2026-11-16)


### Bug Fixes

* fix wrapped classes at load so building a value runs no Ruby ([0d4c834](https://github.com/seuros/bandit_machines/commit/0d4c8346efb6e3813c68fc89a553d1564ad9cc73))

## [0.7.1](https://github.com/seuros/bandit_machines/compare/bandit_machines/v0.7.0...bandit_machines/v0.7.1) (2026-11-16)


### Bug Fixes

* rebuild bandit on matryona 0.5 and drop core slice indexing ([2157556](https://github.com/seuros/bandit_machines/commit/2157556821757abf6e4fd400f7ad6e2807dfb992))

## [0.7.0](https://github.com/seuros/bandit_machines/compare/bandit_machines/v0.6.1...bandit_machines/v0.7.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* bandit ticket refusals name the class received

### Features

* bandit ticket refusals name the class received ([d5cc30f](https://github.com/seuros/bandit_machines/commit/d5cc30ffe54634463c4496b138b0c6b9b243c874))

## [0.6.1](https://github.com/seuros/bandit_machines/compare/bandit_machines/v0.6.0...bandit_machines/v0.6.1) (2026-11-14)


### Bug Fixes

* **deps:** require matryona-machines &gt;= 0.3 and read ArmStats#open with boolean ([7ece99c](https://github.com/seuros/bandit_machines/commit/7ece99c07c8c12177a121209d3696a3642ed68cf))

## [0.6.0](https://github.com/seuros/bandit_machines/compare/bandit_machines/v0.5.0...bandit_machines/v0.6.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* adopt matryona-machines 0.2: symbols! tables, exact-class Ticket, exact Data fields

### Features

* adopt matryona-machines 0.2: symbols! tables, exact-class Ticket, exact Data fields ([6b58ea2](https://github.com/seuros/bandit_machines/commit/6b58ea2370184d1156158928cd3c0a3e6764df2a))

## [0.5.0](https://github.com/seuros/bandit_machines/compare/bandit_machines/v0.4.0...bandit_machines/v0.5.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* seal values, check exact classes natively, clone-then-keep selection

### Features

* seal values, check exact classes natively, clone-then-keep selection ([b120e24](https://github.com/seuros/bandit_machines/commit/b120e242333aeff876a2b3a6cf4a51550ad96277))

## [0.4.0](https://github.com/seuros/bandit_machines/compare/bandit_machines/v0.3.0...bandit_machines/v0.4.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* handles are issued through periscope-machines. Every instance can be built with a scope; a handle from another scope is refused before any lookup; all handle kinds of an instance share one sequence; resumed restores the sequence after a restart. A ticket from another bandit answers UnknownTicket. Serials count from one; next_serial is an Option; revoke_before returns a Result.

### Features

* scope ticket serials through periscope-machines, add Bandit::resumed, issued and revoke_all ([1217d87](https://github.com/seuros/bandit_machines/commit/1217d879479a315a7407ed99d8b493283a347682))

## [0.3.0](https://github.com/seuros/bandit_machines/compare/bandit_machines/v0.2.0...bandit_machines/v0.3.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* see CONVENTIONS: one exhaustive Refusal per crate, Result from every mutator, honoured idempotent repeats, Ruby mirrors the core. No compatibility aliases. open/close return Opening/Closing; tie_break is required; Selection mirrors the core fields.

### Features

* name open and close outcomes, Config, Ratio and Draws as Ruby values, unknown arm answers :unknown_arm ([d94221c](https://github.com/seuros/bandit_machines/commit/d94221cbbf96f6a56638865e9f270a11f98c6077))

## [0.2.0](https://github.com/seuros/bandit_machines/compare/bandit_machines/v0.1.1...bandit_machines/v0.2.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* BanditMachines::Bandit.new no longer takes arms: and opens nothing; the caller opens arms explicitly, as in the Rust core.

### Features

* start every arm closed in the Ruby bandit and drop arms: ([4f4a0fe](https://github.com/seuros/bandit_machines/commit/4f4a0fef6e3aa39bf64dabca933753538f6e1238))

## [0.1.1](https://github.com/seuros/bandit_machines/compare/bandit_machines-v0.1.0...bandit_machines/v0.1.1) (2026-11-12)


### Features

* initial extraction ([850717f](https://github.com/seuros/bandit_machines/commit/850717fa9108a4c70fee063cae97407e1a383845))
