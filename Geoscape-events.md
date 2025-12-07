## Custom player answers
This feature `customAnswers` ruleset property, that would if defined properly, alter Geoscape Event State, removing "OK" button and placing several buttons, that represent a player's reaction to the event. This feature **does not** require `ftaGame: true` property. A modder can define from 2 to 4 custom answers (the invalid number would make the game not loaded with error). For each case of the answer, UI would adapt buttons placement:
![2](https://media.discordapp.net/attachments/595071331222159361/739526875478622342/unknown.png?width=1309&height=913) 
![3](https://media.discordapp.net/attachments/595071331222159361/739564007438024764/unknown.png?width=1461&height=914)

On hitting any button with LMB, the game would spawn all secondary events from the answers list (see below) to represent game reaction on player's choice. The secondary event would spawn at least in 30 minutes after that, giving time to open Ufopaedia if needed to show an article, that was unlocked from the primary event.

Any article can have an additional description, that would help the player to make the right choice. If any presented, on hitting the answer button with RMB small window with that description would be shown. It is recommended to make the player aware there is something under RMB.
![descr](https://media.discordapp.net/attachments/595071331222159361/739607603713146950/unknown.png?width=1442&height=913)

### Rulesets
Sample ruleset:
```
events:
  - name: STR_SNIPPET
    description: STR_RND_STATUS_REPORT_EVENT_DESCRIPTION
    customAnswers:
      0:
        title: STR_ANSWER0
        spawnEvents: [STR_ANSWER0_EVENT]
        description: "STR_SOME_WISE_WORDS"
      1:
        title: STR_ANSWER1
        spawnEvents: [STR_ANSWER1_EVENT]
      2:
        title: STR_ANSWER2
        spawnEvents: [STR_ANSWER2_EVENT0]
        weightedEvents: 
          STR_ANSWER2_EVENT1: 10
          STR_ANSWER2_EVENT2: 90
      3:
        title: STR_ANSWER3
        spawnEvents: [STR_ANSWER3_EVENT, STR_ANSWER4_EVENT]
    timer: 90
    timerRandom: 0
    researchList: [STR_RND_STATUS_REPORT] 
```

## Other
`reputationScore:` map of string to integer values of diplomacy faction reputation score update.

`loyalty` - integer value of loyalty that would be added to the player's loyalty score when this event pops up (for FtA 0.1.8 and later).

`removedCovertOperationsList` - a vector of strings, that represent a vector of covert operations, that would be removed from save's performed operations list.

## Event scripts
Event scripts are processed with Mastermind and also have `allowedProcessor`, `spawnGap` and `randomSpawnGap` properties (see [Mission Scripts additions](https://github.com/723Studio/OpenXcom_FTA/wiki/Mission-design-features#mission-script)).
### Properties that are not supported
`pactCountryTriggers` - there are no countries in FTA (all are infiltrated by lore)