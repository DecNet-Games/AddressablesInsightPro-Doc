---
layout: default
title: Bad Core Rule
parent: Rule Engine
grand_parent: Features
nav_order: 1
---

# Bad Core Rule
{: .fs-9 }

Example of a custom rule.
{: .fs-6 .fw-300 }

---

## Use Case
"Bad Core" assets are critical assets that should *never* be duplicated or included in a remote bundle.

## Implementation
You can create a custom scriptable object rule:

```csharp
[CreateAssetMenu(fileName = "BadCoreRule", menuName = "AddressablesInsightPro/Rules/BadCoreRule")]
public class BadCoreRule : AIPRule
{
    public override bool Validate(AddressableAssetEntry entry)
    {
        // Custom logic to check if 'entry' is a core asset
        // and if it's in a disallowed group.
        return true; 
    }
}
```

## Configuration
1.  Create the rule asset.
2.  Add it to the **Addressables Insight Pro Settings**.
3.  Run the **Rule Validator**.
