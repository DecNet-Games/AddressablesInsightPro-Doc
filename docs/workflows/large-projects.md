---
layout: default
title: Large Projects
nav_order: 5
has_children: true
---

# Workflow: Large Projects
{: .fs-9 }

Managing scale without losing sanity.
{: .fs-6 .fw-300 }

---

## Strategy
For AAA or large-scale projects, organization is key.

### 1. Naming Conventions
Enforce strict naming conventions for groups and labels.

### 2. Automated Validation
Use the **Rule Engine** in your CI/CD pipeline to reject commits that introduce duplications or violate rules.

### 3. Shared Groups
Create dedicated "Shared" groups for common assets (Materials, Shaders, UI Atlases) to prevent implicit dependency duplication.
