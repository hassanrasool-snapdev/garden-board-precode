# PrecodeOS — Feature Inventory Template
<!-- ANCHOR: features -->

> AUTHORITY: Compiled feature inventory, functional requirements, priorities, and MVP slices for the target project.
> NOT_AUTHORITY: Route structure, module placement, schema field names, pricing policy, or deep PRD narrative.
> LOAD_WHEN: Compiling approved PRD shards into a feature inventory or checking requirement IDs during planning.
> CLASS: reference

Creator: Dan Sears / Recode
Document version: v0.1.0
Last updated: 2026-04-26

## Features

| Feature | Source PRD | Status | Summary |
|---|---|---|---|
| Product Discovery Validation | `PRD-001` | compiled | Beginner-safe, advisory discovery protocol (`PRD-001-FR01`–`FR05`) that routes worth-building uncertainty through evidence review, a Discovery Summary, and `proceed \| pause \| narrow \| kill` guidance before PRD shaping. |
| First-Run Confidence + Bootstrap v1 | `PRD-002` | compiled | Read-only Bootstrap Confidence protocol and `scripts/bootstrap-check.py` (`PRD-002-FR01`–`FR06`) that report source/target validity, file groups, exclusions, conflicts, and the first safe next action before any PrecodeOS setup mutation. |
