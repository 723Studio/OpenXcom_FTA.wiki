Here is some summary of other minor FTA engine features, that are optional for the player/modder, as they needed to be enabled with mod's ruleset, user option (see "Advanced: button), or config file setting. All these features are available all time and do not require `ftaGame: true` ruleset property.

## Storage limit user options
`containmentLimitsEnforced` added and functionality of `storageLimitsEnforced` was divided between these two user options. Some reasons for it listed in [discord message](https://discord.com/channels/699764481105854542/701188029544529920/740725247162187848) (to join Discord server use [this link](https://discord.gg/epmtzH9)).

## Ufopaedia encryption
A tiny feature, needed for X-COM: From the Ashes plot. A new global (not in any particular ruleset section) property was added: 

```ufopaediaUnlockResearch: STR_UFOPEDIA_DECRYPTION```

With it, before `STR_UFOPEDIA_DECRYPTION` research article would be discovered, the Ufopadiea geoscape button would be unusable. 

## Deployment Alteration
Two new properties to `alienDeployment` ruleset section were added:
`alternativeDeployment:`- string with deployment that can be used in place of the original one.
`alternativeDeploymentResearch:` - string with research name, that will be used as a trigger for changing deployment.

Important - changing would be done after all other checks, like fake underwater alteration, or changing because of the custom mission. Result deployment can also have an alternative with the trigger if needed even more complex solutions (such jumps are limited to 100 in reasons of keeping sanity). Can be useful if you want to find another way to assault the alien base, for example, having a better attack plan, that would place the player in better conditions (or worse) because of his or her research achievements or with hidden triggers, like arcs. 