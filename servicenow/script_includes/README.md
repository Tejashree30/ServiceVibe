# Script Includes Reference

Located under **Server Development → Script Include** in the `ServiceVibe` scope:

1. **`ServiceVibeAdminUtils`**
   - API Name: `x_snc_servicevibe.ServiceVibeAdminUtils`
   - Purpose: Enforces administrative workflow validations before status transitions.
   - Key methods: `hasCustodyAction(itemId, actionName)`, `canReceive(item)`, `canStore(item)`, `canHandover(item)`.

2. **`ServiceVibeMatcher`**
   - API Name: `x_snc_servicevibe.ServiceVibeMatcher`
   - Purpose: Automated candidate matching across active Lost Reports and Found Items.
   - Key configuration: `MIN_THRESHOLD = 30`, category gating.
   - Key methods: `matchLostItem(lostId)`, `matchFoundItem(foundId)`, `evaluatePair(lostGr, foundGr)`.
   - Uses semantic cosine similarity on stored text and image vectors (with keyword fallback for text).

> Export raw XML or JS from your ServiceNow instance (`System Update Sets` or `Studio`) if you want to archive the exact source code inside this folder.
