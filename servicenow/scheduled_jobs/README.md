# Scheduled Script Executions Reference

| Job Name | Schedule | Event Fired | Purpose |
| :--- | :--- | :--- | :--- |
| `SV - Check Aging Unclaimed Inventory (30+ Days)` | Daily | `x_snc_servicevibe.aging.alert` | Queries active, unclaimed Found Items older than 30 days and queues aging alert events for admin follow-up |
