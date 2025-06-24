### Architecture

![0](https://github.com/user-attachments/assets/9ae218ad-8c50-4112-89a1-5c1f3a939713)  
To use BetterModel's API, you have to know about BM's architecture.

1. **Raw data** - raw data of model file (like .bbmodel)
2. **Blueprint** - converted data to Minecraft's model file
3. **Renderer** - A renderer of blueprint (model, limb)
4. **Tracker** - A tracker of renderer (entity, dummy) 

### Repository
![Maven Central Version](https://img.shields.io/maven-central/v/io.github.toxicity188/BetterModel)  
I published BM's API at [maven central](https://central.sonatype.com/artifact/io.github.toxicity188/BetterModel).
```kotlin
repositories {
    mavenCentral()
}

dependencies {
    compileOnly("io.github.toxicity188:BetterModel:VERSION")
}
```

### API Tester plugin
You can always see my test plugin at [here](https://github.com/toxicity188/BetterModel/blob/master/test-plugin/src/main/java/kr/toxicity/model/test/RollTester.java).  
You can also follow my [MythicMobs support](https://github.com/toxicity188/BetterModel/tree/master/core/src/main/kotlin/kr/toxicity/model/compatibility/mythicmobs/mechanic) to refer how BM's API is work.
```java
    private void playRoll(@NotNull Player player) {
        var input = inputToYaw(player);
        BetterModel.limb("steve")
                .map(r -> r.getOrCreate(player, TrackerModifier.DEFAULT, t -> t.rotation(() -> new ModelRotation(player.getPitch(), packDegree(input + t.registry().adapter().bodyYaw())))))
                .ifPresent(t -> {
                    if (t.animate(b -> true, "roll", AnimationModifier.DEFAULT_WITH_PLAY_ONCE, () -> {
                        BetterModel.plugin().scheduler().asyncTaskLater(3, () -> coolTimeSet.remove(player.getUniqueId()));
                        t.close();
                    })) {
                        if (coolTimeSet.add(player.getUniqueId()) && invulnerableSet.add(player.getUniqueId())) {
                            BetterModel.plugin().scheduler().asyncTaskLater(8, () -> invulnerableSet.remove(player.getUniqueId()));
                            player.setVelocity(player.getVelocity()
                                    .add(new Vector(0, 0, 0.75).rotateAroundY(-Math.toRadians(input + t.registry().adapter().bodyYaw())))
                                    .setY(0.15));
                        }
                    } else t.close();
                });
    }
```
### Gets some model or limb
```java
BetterModel.model("demon_knight"); //A model file in BetterModel/models (for general model with textures)
BetterModel.limb("steve"); //A model file in BetterModel/players (for player model with no textures)
```

### Creates model
You can apply some model to specific entity or player.
```java
EntityTracker tracker = BetterModel.model("demon_knight")
    .map(r -> r.getOrCreate(entity)) //Gets or creates entity tracker by this renderer to some entity.
    .orElse(null);
```
```java
EntityTracker tracker = BetterModel.model("demon_knight")
    .map(r -> r.create(entity, TrackerModifier.DEFAULT, t -> t.tint(0x0026FF))) //Creates entity tracker with pre-spawn task.
    .orElse(null);
```
Also, you can create some model to dummy.

```java
DummyTracker tracker = BetterModel.model("demon_knight")
    .map(r -> r.create(location)) //Creates some dummy tracker to this location.
    .orElse(null);

DummyTracker skinTracker = BetterModel.limb("steve")
    .map(r -> r.create(location, player)) //Creates some dummy tracker to this location and player's skin profile.
    .orElse(null);
```

### Gets entity tracker's registry
```java
EntityTrackerRegistry.registry(uuid); //Gets registry from some uuid
EntityTrackerRegistry.registry(entity); //Gets or creates registry from some entity
``` 

### Checks some entity is hitbox entity
```java
if (entity instanceof HitBox hitbox) {
    Entity source = hitbox.source(); //Gets source entity
    EntityTrackerRegistry source = hitbox.registry().orElse(null); //Gets source entity's registry
}
```

### Runs animation
```java
EntityTracker tracker = EntityTrackerRegistry.registry(entity).tracker("model"); //Gets tracker from registry.
if (tracker == null) return; //Null check.
tracker.animate("animation_name", AnimationModifier.DEFAULT_WITH_PLAY_ONCE, () -> { 
    //Do stuff when this animation is being removed.
});
```

### Gets bone
```java
EntityTracker tracker = EntityTrackerRegistry.registry(entity).tracker("model"); //Gets tracker from registry.
if (tracker == null) return; //Null check.
RenderedBone bone = tracker.bone("bone_name") //Searches bone by it's raw name.
```

### Gets bone's world position
```java
EntityTracker tracker = EntityTrackerRegistry.registry(entity).tracker("model"); //Gets tracker from registry.
if (tracker == null) return; //Null check.
RenderedBone bone = tracker.bone("bone_name") //Searches bone by it's raw name.
if (bone == null) return; //Null check.
Vector3f wpos = bone.hitBoxPosition(); //Gets bone's world relative position.
Location finalLocation = entity.getLocation().add(wpos.x, wpos.y, wpos.z) //Final bone's world position = base entity's location + bone's position
```

### Gets bone's currently played animation
```java
EntityTracker tracker = EntityTrackerRegistry.registry(entity).tracker("model"); //Gets tracker from registry.
if (tracker == null) return; //Null check.
RenderedBone bone = tracker.bone("bone_name") //Searches bone by it's raw name.
if (bone == null) return; //Null check.
RenderedBone.RunningAnimation runningAnimation = bone.runningAnimation();
```

### Hide/Show some model tracker
```java
EntityTracker tracker = EntityTrackerRegistry.registry(entity).tracker("model"); //Gets tracker from registry.
if (tracker == null) return; //Null check.
boolean hideSuccess = tracker.hide(player); //Hide
boolean showSuccess = tracker.show(player); //Show
```
### Gets animation's length
```java
BetterModel.limb("steve") //Gets model first
    .flatMap(r -> r.animation("roll")) //Flat map to optional animation
    .map(BlueprintAnimation::length) //Gets animation's length second
    .orElse(0F) //Null value
```

### Add view/spawn/hide filter
```java
@EventHandler
public void spawn(CreateTrackerEvent event) {
    event.tracker().getPipeline().viewFilter(player -> !player.isAfk()) //Prevents sending animation packet when player is AFK
}
```

### Removes some tracker
```java
EntityTracker tracker = EntityTrackerRegistry.registry(entity).tracker("model"); //Gets tracker from registry.
if (tracker == null) return; //Null check.
tracker.close();
```

### Removes all tracker of some entity
```java
EntityTrackerRegistry.registry(entity).close();
```