## Summary

This feature adds a ruleset-driven diplomacy dialogue for FtA. Instead of a dialogue tree, the player is presented with a list of independent actions. Each action defines its own availability conditions and its effects.

The dialogue is intended to be used from the diplomacy UI via the Talk button.

## User flow

1. The player opens the diplomacy screen for a faction.
2. The player presses Talk.
3. A dedicated dialogue screen is opened:
   - A faction greeting is shown.
   - A list of available diplomacy actions is shown.
4. The player selects an action.
5. The action effects are applied (for example: text response, reputation changes, event scripts, treaty changes, cooldowns).
6. Depending on the action settings, the dialogue either:
   - stays open and refreshes the available actions, or
   - enters “exit mode” (close prompt) and closes only on the next input, or
   - navigates to a different diplomacy screen (for example hiring personnel).

## diplomacyFactions additions

Diplomacy factions may define dialogue visuals and greetings.

Supported properties:

| Field | Data type | Description | Required | Default |
| --- | --- | --- | --- | --- |
| diplomacyBackground | string | Overrides the regular faction background for the diplomacy dialogue screen. If not set, the regular background is used. | No | empty |
| greetings | map<int, string \| seq<string>> | Greeting strings selected by reputation level. The value for each level may be either a single string or a list of strings (a random entry is chosen when the dialogue opens). | No | empty |

Greeting selection logic:

- The system first tries to find greetings for the exact reputation level.
- If there is no exact match, it falls back to the nearest lower reputation level; if none exists, to the nearest higher one.
- If no greetings are available at all, the greeting text is empty.

Example:

```yaml
  - type: STR_FACTION_EXAMPLE
    diplomacyBackground: STR_MY_FACTION_BG
    greetings:
      0:
        - STR_DIPLOMACY_GREETING_NEUTRAL_1
        - STR_DIPLOMACY_GREETING_NEUTRAL_2
      1: STR_DIPLOMACY_GREETING_FRIENDLY
      -1:
        - STR_DIPLOMACY_GREETING_HOSTILE_1
        - STR_DIPLOMACY_GREETING_HOSTILE_2
```

## diplomacyActions ruleset API

Diplomacy actions are defined under the diplomacyActions ruleset section. Each entry is independent.

## Top-level fields

| Field | Data type | Description | Required | Default |
| --- | --- | --- | --- | --- |
| type | string | Unique identifier of the action. | Yes | N/A |
| faction | string | Diplomacy faction type this action belongs to. Only actions matching the currently opened faction are considered. | Yes | N/A |
| text | string | List entry displayed to the player. | Yes | N/A |
| tooltip | string | Tooltip text shown on mouse-over. | No | empty |
| listOrder | int | Sorting key used in the dialogue list (ascending). | No | 0 |
| conditions | map | Availability rules (logical AND). | No | empty |
| effects | map | Effects applied when the player selects this action. | No | empty |

## Sorting and display

When the dialogue screen builds the list of actions, it:

1. filters actions by faction
2. filters actions by conditions
3. sorts the resulting list:
   - actions with specialNavigation: EXIT are always shown at the bottom
   - remaining actions are sorted by listOrder ascending
   - for equal listOrder values, the order is preserved as defined in the ruleset (stable ordering)

## conditions

All conditions are combined using logical AND. If any condition fails, the action is hidden.

Supported properties:

| Field | Data type | Description | Required | Default |
| --- | --- | --- | --- | --- |
| reputationLevelMin | map<string,int> \| seq<map<string,int>> | Minimum reputation level constraint (inclusive), keyed by diplomacy faction type. | No | empty |
| reputationLevelMax | map<string,int> \| seq<map<string,int>> | Maximum reputation level constraint (exclusive), keyed by diplomacy faction type. | No | empty |
| loyaltyMin | int | Minimum global loyalty constraint (inclusive). | No | unset |
| loyaltyMax | int | Maximum global loyalty constraint (exclusive). | No | unset |
| fundsMin | int | Minimum funds constraint (inclusive). | No | unset |
| fundsMax | int | Maximum funds constraint (exclusive). | No | unset |
| researchTriggers | map<string,bool> | Research completion constraints. If true, the research must be completed; if false, it must not be completed. | No | empty |
| itemTriggers | map<string,bool> | Item obtained constraints. If true, the item must have been obtained; if false, it must not have been obtained. | No | empty |
| treaties | map<string,bool> | Treaty presence constraints. If true, the treaty must be present; if false, it must not be present. | No | empty |
| timerCooldown | int | If set and greater than 0, the action is hidden while on cooldown for this faction. The cooldown is stored per faction and per action type. | No | unset |

Example:

```yaml
  - type: STR_DIPLOMACY_ACTION_EXAMPLE
    listOrder: 10
    faction: STR_FACTION_EXAMPLE
    text: STR_DIPLOMACY_ACTION_TEXT
    tooltip: STR_DIPLOMACY_ACTION_TOOLTIP
    conditions:
      reputationLevelMin:
        STR_FACTION_EXAMPLE: 0
      loyaltyMin: 10
      fundsMin: 50000
      researchTriggers:
        STR_RESEARCH_EXAMPLE: true
      itemTriggers:
        STR_ITEM_EXAMPLE: true
      treaties:
        pact_trade: true
      timerCooldown: 48
```

## effects

Effects are applied when the player selects an action.

Supported properties:

| Field | Data type | Description | Required | Default |
| --- | --- | --- | --- | --- |
| responseText | string | Text displayed in the reply area after selecting the action. | No | empty |
| reputationChanges | map<string,int> | Reputation score delta, keyed by diplomacy faction type. Reputation levels are recalculated after applying deltas. | No | empty |
| eventScript | string | Runs the named event script. | No | empty |
| funds | int | Funds delta applied to the player. | No | unset |
| loyalty | int | Global loyalty delta applied to the player. | No | unset |
| spawnMission | string | Spawns the specified alien mission (requires a geoscape context and an available base). | No | empty |
| changeTreaty | map<string,bool> | Enables or disables treaties on the target faction. | No | empty |
| specialNavigation | string | Special navigation command. Supported values: EXIT, HIRE_SOLDIERS. | No | NAV_NONE |

## specialNavigation behavior

- EXIT
  - The dialogue enters “exit mode”.
  - The actions list is replaced with a single prompt (close instruction).
  - The dialogue closes only on the next user input (click or key press), not on the triggering click.

- HIRE_SOLDIERS
  - The dialogue navigates to the hiring screen for the faction.

Example:

```yaml
  - type: STR_DIPLOMACY_ACTION_TRADE
    listOrder: 20
    faction: STR_FACTION_EXAMPLE
    text: STR_DIPLOMACY_ACTION_TRADE_TEXT
    effects:
      responseText: STR_DIPLOMACY_TRADE_RESPONSE
      funds: -25000
      loyalty: 1
      reputationChanges:
        STR_FACTION_EXAMPLE: 50
      changeTreaty:
        pact_trade: true
      timerCooldown: 72

  - type: STR_DIPLOMACY_ACTION_GOODBYE
    listOrder: 999999
    faction: STR_FACTION_EXAMPLE
    text: STR_DIPLOMACY_ACTION_GOODBYE_TEXT
    effects:
      responseText: STR_DIPLOMACY_GOODBYE_RESPONSE
      specialNavigation: EXIT
```

## Loading and validation

Diplomacy actions are loaded from rulesets and then cross-linked after loading.

During cross-linking (after-load phase), string references are resolved to rule pointers:

- faction names used by the action and by its reputation constraints/changes
- research references
- item references
- event scripts
- alien missions

If a referenced rule cannot be resolved, the ruleset load fails (fail-fast) to prevent silent content errors.

## Cooldowns

If an action defines conditions.timerCooldown, the action type is tracked on the faction as a cooldown timer.

- When the action is selected, the cooldown is set to the specified value.
- While the cooldown is active, the action is hidden.
- Cooldowns tick down with geoscape time progression.

## Notes and recommended practices

- Keep listOrder ranges sparse (for example 10, 20, 30) to allow inserting new actions later.
- Use EXIT actions with very large listOrder to guarantee they are displayed at the bottom.
- Prefer using responseText for narrative responses and reserve eventScript/spawnMission for gameplay consequences.
- Avoid defining actions that can become available and unavailable rapidly without a cooldown, as it can cause the action list to fluctuate.
