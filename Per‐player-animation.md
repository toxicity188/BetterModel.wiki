## Per-player animation
![](https://github.com/user-attachments/assets/39e72652-d484-48a6-85d0-47e18d382275)
* * *
BetterModel supports **animation model per each player**.

## Usage in Citizens2
```
/npc animate <animation> [speed] [player] - Animates this model
```

## Usage in API
```java
AnimationModifier modifier = AnimationModifier.builder()
    .player(player) //Sets target player
    .type(AnimationIterator.Type.PLAY_ONCE)
    .build()

//Animate some model with this modifer
model.animate(animation, modifier)
```