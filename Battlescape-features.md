# Friendly fire
Additional logic for process of damaging unit was added
```cpp
if (attack.attacker != nullptr)
{
    if ((attack.attacker->getFaction() == FACTION_PLAYER && this->getFaction() == FACTION_PLAYER)
        && (attack.type == BA_AUTOSHOT || attack.type == BA_SNAPSHOT || attack.type == BA_AIMEDSHOT || attack.type == BA_HIT) 
        && save->getGeoscapeSave()->isFtAGame())
    {
        int baseChange = -5;
        this->moraleChange(baseChange - (2 * save->getGeoscapeSave()->getDifficultyCoefficient()) - RNG::generate(0, 5));
        attack.attacker->moraleChange(baseChange + (2 * save->getGeoscapeSave()->getDifficultyCoefficient()) + RNG::generate(0, 5));

        this->setFrienlyFired(true);
    }
}
```

# Stealth and alarm level

