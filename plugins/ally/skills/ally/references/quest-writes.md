# Quest writes through Ally MCP

Use the authenticated tool schemas in Codex or Claude Code to check whether
the connected server supports Quest writes. The current `createQuest` schema
includes `scenario`, and `editQuest` requires `baseRevision`. If either schema
is older or a write returns `notImplemented`, explain that Quest writes are
unavailable on that connection and keep any authored scenario as local JSON.
After upgrading the plugin or server, start a fresh session to rediscover the
tools before retrying.

## Create an unpublished Quest

1. Resolve the target organization with `listOrganizations`. Quest creation
   requires `quests:create` in that organization.
2. Call `createQuest` with `organizationId` and `title`. To start with a selected
   scenario, pass a complete `QuestScenario` JSON object as `scenario`. Use the
   `$ally-quest-scenario` skill to author and validate new scenarios.
3. Use synthetic media for a new draft. To include a file, upload it to the
   draft in Ally and add its Quest-owned reference with `editQuest`.

## Edit a Quest

1. Resolve the Quest ID with `listQuests`, then call `getQuest`. Read
   `organizationId`, `questId`, and `quest.content_revision` from the tool
   result's `data` object. A revision of zero is valid.
2. Call `editQuest` with those IDs and the revision as `baseRevision`. Supply
   `title`, `scenario`, or both. Quest editing requires `quests:edit` in the
   organization.
3. For a scenario change, find the selected object in
   `quest.quest_data.generated_scenarios` using `quest.quest_data.selected_scenario_id`.
   Send the complete edited object with the same scenario ID. Keep existing
   inject, poll, option, and media references unless the requested edit changes
   them. For uploads, preserve their `s3_key` and omit temporary `view_url`
   values. If there is no selection, the supplied scenario becomes selected.
4. On a revision conflict, call `getQuest` again and reconcile the requested
   changes with the latest saved content before retrying.

Both writes return the saved Quest. Verify the resulting title, scenario, or
revision with `getQuest` before reporting the result. For a reusable global
draft, use `$ally-scenario-template`.
