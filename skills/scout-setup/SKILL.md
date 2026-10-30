---
name: scout-setup
description: Create, change, or remove a CarScout saved car search when the user wants to manage a scout. Use the connected account and preserve criteria the user did not change.
---

# Manage a saved car search

Use the CarScout MCP tools. Account tools require a connected account with existing paid access. Let the host handle the account connection; never ask for passwords, API keys, or access tokens in chat. An access error is not an empty list of scouts.

## Create a scout

1. Read the current tool schema. Translate the request into its supported fields. Ask for missing details that change the search, such as a ZIP code for a distance limit. If a requested filter or vehicle combination is unsupported, explain that limit and clarify before saving. Do not drop filters or split one search into extra scouts.
2. Use `list_scouts` and `check_limits` to check existing searches and available capacity. Keep the `creationRequestId` and `requestExpiresAt` returned by `check_limits`. The ID expires after 24 hours. If a matching scout already exists, show it and clarify whether a separate search is intended. If the account exceeds the 100-scout read limit, ask the user to review it in CarScout; do not infer that no duplicate exists.
3. Show the proposed criteria in plain language, including trim, years, price, mileage, location, and any include or exclude filters the user specified. Obtain confirmation of this exact search before `create_scout`.
4. Set `requestId` to the `creationRequestId` returned by `check_limits`. Never generate an ID yourself. Retry only before `requestExpiresAt`, using the same ID and original name and criteria. If the result is uncertain, read the saved scouts first. Never obtain a new ID to bypass a conflict, expiry, or uncertain result.
5. Report the returned scout ID and saved criteria. Say that checks run roughly every 24 hours and new matches or price drops arrive in a daily digest email. Creating a scout does not establish that results are already available.

A retry can return the scout's current state if someone edited it after creation. Report that state without restoring the original criteria. If the result says the request completed and its scout was deleted, stop; that request cannot recreate it. If the ID expired, read the account state and resolve the original result. Obtain another ID only after the user confirms a separate creation.

## Change or remove a scout

Read the target with `get_scout`. Resolve an ambiguous name or target before a write. For `update_scout`, send only the fields the user wants to change and the `expectedUpdatedAt` value from the scout they reviewed. For a vehicle-specific edit in a multi-vehicle scout, use the matching `vehicleIndex`. Preserve the other vehicle combinations and all untouched include or exclude filters.

Use `vehicleCombinations` only when the user confirms the complete replacement list. For filter objects, supply only the `includes` or `excludes` side to change. An empty array clears that side; omission preserves it.

If an update reports a conflict, read the current scout, explain what changed, and confirm the revised edit before retrying. Do not silently overwrite another edit.

Before `delete_scout`, confirm the exact scout and explain that deletion stops its checks and removes its saved alerts. A request to delete "that one" is insufficient when several scouts could match.

Use the tool result to state whether the action succeeded. On uncertain results, read the account state before another write. Do not sell subscriptions, promote upgrades, or direct the user to checkout through this workflow.
