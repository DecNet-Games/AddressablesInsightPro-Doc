---
layout: default
title: Duplication Radar
parent: Features
nav_order: 1
---

# Duplication Radar
{: .fs-9 }

The core selling feature of Addressables Insight Pro.
{: .fs-6 .fw-300 }

---

## The Problem
Addressables are powerful, but they have a hidden flaw: **implicit duplication**. If Asset A and Asset B both reference Material M, and they are in different bundles, Material M gets included in *both* bundles. This leads to:
*   **Wasted Memory:** You load two copies of the same texture/shader.
*   **Increased Build Size:** Your app is larger than it needs to be.
*   **Broken References:** Scripts referencing the "shared" material might not work as expected.

## The Solution
Duplication Radar scans your entire Addressable setup and identifies every single duplicated asset.

### Features
*   **Severity Score:** Instantly see which duplications are saving you the most memory.
*   **Visual Color Coding:**
    *   **<span style="color:green">Green</span>**: Shared correctly.
    *   **<span style="color:yellow">Yellow</span>**: Minor duplication.
    *   **<span style="color:red">Red</span>**: Heavy duplication (Immediate action required).
*   **One-Click Fix:** Move duplicated assets to a "Shared" group with a single click.

## How to Use
1.  Open the Dashboard.
2.  Click **Scan Project**.
3.  Navigate to the **Duplication** tab.
4.  Review the list of duplicated assets.
5.  Select an asset to see which bundles are pulling it in.
6.  Click **"Move to Shared"** to automatically create a shared group and move the asset there.
