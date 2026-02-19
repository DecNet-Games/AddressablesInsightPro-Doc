---
layout: default
title: Circular Detection
parent: Features
nav_order: 4
---

# Circular Dependency Detection
{: .fs-9 }

Prevent build failures and runtime crashes.
{: .fs-6 .fw-300 }

---

## What is a Circular Dependency?
Occurs when Group A depends on Group B, and Group B depends on Group A. This makes it impossible for Unity to determine which bundle to load first.

## How We Help
Addressables Insight Pro scans your group definitions and identifies these loops *before* you build.

> [!WARNING]
> Circular dependencies can cause infinite loading loops at runtime!

## Fixing Circular Dependencies
The tool will suggest breaking the loop by:
1.  Moving the shared asset causing the dependency to a 3rd "Shared" group.
2.  Changing the asset reference type.
