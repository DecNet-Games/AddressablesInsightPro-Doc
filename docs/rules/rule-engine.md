---
layout: default
title: Rule Engine
parent: Features
has_children: true
nav_order: 5
---

# Rule Engine
{: .fs-9 }

Enforce strict standards across your project.
{: .fs-6 .fw-300 }

---

## Overview
The Rule Engine allows you to define constraints for your Addressables content. This prevents "bad" assets from slipping into your build.

## Core Rules

### Max Texture Size
Enforce a maximum texture resolution (e.g., 2048px). Any texture larger than this will be flagged.

### Compression Check
Ensure all Audio clips are set to "Compressed in Memory".

### Duplicate Asset Check (Strict)
Fail the build if any asset is duplicated more than X times.

[See Bad Core Rule Example](./badcore-rule.md){: .btn .btn-outline }
