---
'@mastra/core': patch
---

Fixed `cloneStep()` dropping `requestContextSchema`, which let a cloned step accept request contexts that the original step's schema would reject. The cloned step now fails validation the same way the original does.
