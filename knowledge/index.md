---
okf_version: "0.3"
title: okf knowledge
description: Decisions, constraints and runbooks that explain why okf is built the way it is.
---

**Archived 2026-12-11.** This checker is for OKF v0.2 and is no longer maintained. Use upstream OKF v0.3 and its validator: https://github.com/open-knowledge-format/open-knowledge-format

# Subdirectories

* [constraints](constraints/index.md) - What this checker cannot decide for itself: a spec that changes without a version, and a YAML decoder that answers before a rule can look.
* [decisions](decisions/index.md) - How the tool draws its lines: one module, a staging tier with one promotion condition, and a verifier that stamps only what it proved.
* [defects](defects/index.md) - Bugs whose interesting part was that nothing could see them.
