---
layout: default
title: Mobile Projects
nav_order: 4
has_children: true
---

# Workflow: Mobile Projects
{: .fs-9 }

Optimizing for constrained devices.
{: .fs-6 .fw-300 }

---

## Strategy
For mobile, memory and build size are critical.

### 1. Unique Bundles
Avoid duplicating large assets. Use the **Duplication Radar** aggressively. Even a single 2MB texture duplicated 5 times is 10MB wasted.

### 2. Compression
Use the **Build Size Analyzer** to verify texture compression settings (ASTC 6x6 or higher recommended).

### 3. Scene Granularity
Split large scenes into smaller, additive Addressable scenes to keep the memory footprint low.
