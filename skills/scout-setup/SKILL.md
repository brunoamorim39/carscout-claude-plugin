---
name: scout-setup
description: Create, update, or delete a CarScout saved car search. Use when the user wants to set up or change a scout on their connected account.
---

# Manage a saved car search

Use the CarScout account tools. Let the host handle sign-in; never ask for passwords, API keys, or tokens in chat. An access error is not an empty list of scouts.

## Create a scout

1. Map the user's request to supported tool fields. Ask for missing details that change the search (like a ZIP code for a distance radius), and say if a requested filter isn't supported rather than dropping it silently.
2. Call `list_scouts` and `check_limits` to check for duplicates and available capacity. Keep the `creationRequestId` and `requestExpiresAt` from `check_limits` (valid 24 hours). If the account exceeds the 100-scout read limit, ask the user to manage scouts in CarScout.
3. Show the proposed criteria in plain language (trim, years, price, mileage, location, includes/excludes) and confirm before calling `create_scout`.
4. Pass `creationRequestId` as `requestId` — never generate an ID yourself. On an uncertain result, call `list_scouts` first and retry with the same `requestId` and criteria before expiry rather than getting a new ID.
5. Report the scout ID and saved criteria. Scouts check roughly every 24 hours and email a daily digest when new matches or price drops appear.

If a retry returns a scout edited after creation, report its current state. If the ID expired or the scout was already deleted, check the account state and confirm a fresh creation before calling `check_limits` again.

## Change or remove a scout

Read the target with `get_scout` first (clarify if the name is ambiguous). For `update_scout`, send only the changed fields and `expectedUpdatedAt` from the scout you read. Use `vehicleIndex` to edit one vehicle in a multi-vehicle scout, and `vehicleCombinations` only to replace the full list after confirmation. For filter objects, supply only the `includes` or `excludes` side to change (an empty array clears that side; omitting preserves it).

On an update conflict, re-read the scout, show what changed, and confirm before retrying.

Before `delete_scout`, confirm the exact scout — deletion stops its daily checks and removes its saved alerts. Report the tool result clearly; don't push upgrades or checkout links.
