# Business Rules Reference

Located under **Server Development → Business Rule** in the `ServiceVibe` scope (8 active rules):

| Business Rule Name | Table | Timing | Purpose |
| :--- | :--- | :--- | :--- |
| `Generate Attachment Image Embedding` | Attachment (`sys_attachment`) | Async | Generates image embeddings when an image is attached to a Lost Report or Found Item |
| `Generate Found Report Embedding` | Found Item | Async (Insert/Update) | Generates text embedding for Found Item |
| `Generate Lost Report Embedding` | Lost Report | Async (Insert/Update) | Generates text embedding for Lost Report |
| `SV - Set Custody Timestamp` | Custody Log | Before Insert | Auto-populates `Timestamp` |
| `SV - Set Found Item Defaults` | Found Item | Before Insert | Sets default `Status = Submitted` |
| `SV - Set Lost Report Defaults` | Lost Report | Before Insert | Sets default `Status = Open` |
| `SV - Trigger Matching on Found Item` | Found Item | After Insert/Update | Triggers `ServiceVibeMatcher.matchFoundItem()` |
| `SV - Trigger Matching on Lost Report` | Lost Report | After Insert/Update | Triggers `ServiceVibeMatcher.matchLostItem()` |
