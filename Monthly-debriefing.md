At the end of each month, just like in vanilla, the game concludes player results and calculate important statistics. There are some major changes in that process if `ftaGame` property was set to a `true` state. **!IMPORTANT!** For proper work modder should define `loyaltyRatings` property, like that
```
loyaltyRatings:
   5000: STR_L_RATING_AMAZING
   2000: STR_L_RATING_PERFECT
   1000: STR_L_RATING_VERY_GOOD
   500: STR_L_RATING_GOOD
   250: STR_L_RATING_OK
   0: STR_L_RATING_MEH
   -350: STR_L_RATING_BAD
   -99999: STR_L_RATING_TERRIBLE
```
These strings would reflect the message that would be shown to the player to represent loyalty status among X-COM people. If not defined, the game would be confused a bit and would judge rating instead (like in vanilla), and it can lead to untested cases!