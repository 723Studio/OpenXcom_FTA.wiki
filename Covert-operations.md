# Overview

Covert operations are a major gameplay feature in **X-COM: From the Ashes**.

An operation can be launched from any base that meets its requirements. While an operation is running:
- Assigned personnel remain attached to the base (still consuming living space), but are unavailable for other activities.
- Assigned soldiers are locked similarly to being out on a craft.
- Before launching, the player configures the operation: assigns personnel and selects the equipment and armor set.

Operation **success odds** and **duration** are calculated from:
- the operation rules (`covertOperations` ruleset entry),
- squad composition and soldier stats (including non-linear effects for some stats),
- some equipment/armor constraints and special item-category effects,
- base bonuses,
- difficulty modifiers.

The UI intentionally shows only **approximate** results (e.g. “Good” chances, “Several weeks” duration). Exact values can be seen in debug mode.

> Note: Covert operations can resolve into **success**, **failure**, or **critical failure**.

![New Covert operation UI](https://camo.githubusercontent.com/a487b4855f56c8f985d39b2bb63e4e1ea883145958bd4901b70284ec64388f79/68747470733a2f2f6d656469612e646973636f72646170702e6e65742f6174746163686d656e74732f3730313138383032393534343532393932302f3731343138303330303733373038353437302f756e6b6e6f776e2e706e673f77696474683d31343531266865696768743d393037)

Once launched, an operation advances daily. During the process it may spawn progress events. When it finishes, the game resolves the outcome and can apply a variety of consequences:
- score, funds, loyalty
- research unlock(s)
- diplomacy reputation changes
- item rewards
- spawning a geoscape alien mission
- pushing an immediate tactical battle via an alien deployment

If the operation generates a tactical battle, the operation’s assigned soldiers and its internal item container are used to set up the battlescape resolution.

# Rulesets

Each operation is defined in the `covertOperations:` section.

The ruleset is loaded by the engine from YAML (see `src/Mod/RuleCovertOperation.cpp`). The list below reflects the **actual keys** read by the current code path.

Field legend:
- **Type** is the conceptual type as used in rulesets.
- **Default** is the engine default if omitted.
- “weighted list” means a mapping like `ID: weight` that is randomly chosen.

| Name | Type | Meaning | Default / Notes |
| --- | --- | --- | --- |
| `name` | string | Operation identifier (also the UI label) | **Required** |
| `description` | string | Description shown on the start screen | empty |
| `categories` | list<string> | Category tags used for odds calculation and UI display | empty |
| `successBackground` / `failureBackground` | string | Background surface for finish screen | empty |
| `successDescription` / `failureDescription` | string | Finish screen text | empty |
| `successMusic` / `failureMusic` | string | Finish screen music track | empty (UI decides fallback) |
| `successEvent` / `failureEvent` | string | Event spawned on success/failure | empty; validated in `afterLoad()` |
| `progressEvent` | weighted list (events) | Event that can spawn during the operation | empty; chosen by weight |
| `repeatProgressEvent` | bool | If false, progress event can be spawned at most once | `false` |
| `progressEventChance` | int | Percent chance per day to spawn the chosen progress event | `0` |
| `requires` | list<string> | Research that must be unlocked to see/start the operation | empty |
| `requiresBaseFunc` | list<string> | Base functionality requirements | empty |
| `allowedRoles` | list<int> | Allowed roles for assignment | empty |
| `soldiersMin` | int | Minimum soldiers required | `1` (must be >= 1) |
| `soldiersMax` | int | Maximum soldiers allowed | defaults to `soldiersMin` if omitted/0; must be >= `soldiersMin` |
| `optionalSoldierEffect` | int | Bonus per extra soldier above `soldiersMin` | `0` |
| `soldierTypeEffectiveness` | map<string,int> | Soldier-type effectiveness (%) by soldier ruleset type | empty |
| `baseChances` | int | Base success chance before modifiers | `50` |
| `costs` | int | Base duration in hours | `0` (must be >= 0) |
| `danger` | int | Danger level affecting harm on failure/critical failure | `0` |
| `trapChance` | int | Trap chance on failure when a trap deployment is defined | `0` (critical failure adds +35) |
| `instantSuccessDeployment` | weighted list (alienDeployments) | Deployment to start immediately on success | empty |
| `instantTrapDeployment` | weighted list (alienDeployments) | Deployment used as “trap” on failure | empty |
| `successMissions` / `failureMissions` | weighted list (alienMissions) | Alien mission type spawned on success/failure | empty |
| `successScore` / `failureScore` | int | Score applied on success/failure | `0` (critical failure also applies extra `-300` score) |
| `successLoyalty` / `failureLoyalty` | int | Loyalty delta applied on success/failure | `0` |
| `successFunds` / `failureFunds` | int | Funds delta applied on success/failure | `0` |
| `successResearchList` / `failureResearchList` | list<string> | Research list; the engine unlocks the first unresearched entry from the list | empty |
| `requiredReputationLvl` | map<string,int> | Reputation level thresholds required to see/start the operation | empty |
| `successReputationScore` / `failureReputationScore` | map<string,int> | Reputation score deltas by diplomacy faction | empty |
| `successItemNames` / `failureItemNames` | weighted list (item bundles) | Weighted item bundles that become operation rewards | empty; validated in `afterLoad()` |
| `addSoldiers` | map<string,int> | Adds new soldiers of a given soldier type on completion | empty; validated in `afterLoad()` |
| `requiredItems` | map<string,int> | Items required to start the operation | empty; validated in `afterLoad()` |
| `bonusItems` | map<string,int> | “Bonus” items that improve odds when included | empty; validated in `afterLoad()` |
| `bonusItemsEffect` | int | Odds penalty per missing bonus-item unit | `5` |
| `removeRequiredItemsOnSuccess` | bool | Consume required items on success | `true` |
| `removeRequiredItemsOnFailure` | bool | Consume required items on failure | `false` |
| `allowAllEquipment` | bool | If true, disables heavy/concealable item-category effects | `false` |
| `concealedItemsBonus` | int | Controls the concealed/heavy equipment odds effect | `20` |
| `itemSpaceLimit` | double | Item-space limit (currently used by UI/logic that may evolve) | `-1` |
| `itemSpaceEffect` | double | Currently not used in odds (kept for future/legacy) | `10` |
| `allowedArmor` | list<string> | Armor types that avoid armor penalty | empty |
| `armorEffect` | int | Odds penalty per soldier wearing non-allowed armor | `20` |
| `specialRule` | string | Hardcoded special behaviors (FtA story hooks) | empty |
| `listOrder` | int | List ordering weight for UI lists | `0` (filled from list order if 0) |

## Notes on a few fields

- `progressEvent` is not a single string in current code; it is a **weighted chooser** of event IDs.
- `requiredItems` are used as a **hard gate** to start the operation (Start button is hidden until the operation item container satisfies the required counts). They do **not** directly modify odds.
- `bonusItems` affect odds (missing bonus items reduce odds).

# Calculation of success chance

The current odds and duration calculation is implemented in `src/Basescape/CovertOperationStartState.cpp`.

## High-level flow

1) **Base chance**
- Start with `baseChances`.
- Apply a difficulty multiplier to base chances.

2) **Extra soldiers bonus**
- If assigned soldiers > `soldiersMin`, add `(assigned - soldiersMin) * optionalSoldierEffect`.

3) **Bonus items**
- Missing “bonus items” apply a penalty: `bonusItemsEffect * missingCount`.

4) **Armor constraint**
- If `allowedArmor` is set, each soldier wearing armor not in the list applies `armorEffect` penalty.

5) **Soldier stats contribution**
- Categories decide which stats matter. For each assigned soldier, the code adds contributions (then normalizes by the number of primary categories and applies soldier-type effectiveness if configured):
  - `STR_INVESTIGATION`: investigation, perception, interrogation
  - `STR_INFILTRATION`: stealth, perception, interrogation, plus a non-linear bravery factor
  - `STR_NEGOTIATION`: charisma
  - `STR_DECEPTION`: deception, plus a non-linear bravery factor
- Psi stats contribute if the game’s psi requirements are researched. Without psi readiness, psi strength still contributes defensively at a reduced rate.

6) **Leadership / ranks**
- Additional bonus is applied based on highest role-rank in squad (non-linear) and average rank.

7) **Equipment category effects (FtA-specific)**
- If `allowAllEquipment` is false:
  - all-concealable loadouts get a bonus relative to mixed loadouts,
  - heavy weapons apply an additional penalty,
  - the magnitude is influenced by difficulty and `concealedItemsBonus`.

8) **Base bonus + clamp**
- Add base operation boost (from base intel/boost systems).
- Clamp final chance to a maximum of 200.

## Duration calculation

- Start with `costs` (hours).
- If final chances are above 100, duration is reduced using a non-linear function (higher “over 100” reduces time more), then rounded.

## Resolution roll (success / failure / critical failure)

Resolution occurs when `spent >= cost`.

- Roll a number in `[0..99]`.
- **Success** if `roll < successChance`.
- **Critical failure** if `roll > successChance + critFailCoef`, where `critFailCoef` depends on difficulty.
- On critical failure, score additionally decreases by 300.

If a trap deployment is configured and the operation failed:
- the engine rolls trap activation using `trapChance` (critical failure adds +35),
- if triggered, a tactical mission is generated using the chosen trap deployment.

### Effective stat impact
Some characteristics have a non-linear effect on their contribution. This is implemented as a helper function (see `statEffectCalc` in `CovertOperationStartState.cpp`).

Conceptually, the function:
- grows quickly around an inflection region,
- saturates near an upper limit,
- supports tuning via 4 coefficients `a, b, c, d`.

Coefficients meaning:
- `a` — shifts the inflection to the right
- `b` — controls steepness
- `c` — upper limit
- `d` — starting value at 0
A spreadsheet used for tuning:
- https://docs.google.com/spreadsheets/d/1zKO1rI2bdYjnB7RuCmcYUNbm2wQ8g0_5ktUrCKcg9FU/edit?usp=sharing