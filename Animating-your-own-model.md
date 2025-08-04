## Animating your own model
![](https://github.com/user-attachments/assets/611cb276-f603-40f9-bb7a-345e4f5b8d66)  
* * *
As you can see, BetterModel supports model animation.

#### Built-in animation
There are some built-in animation to run automatically.

- idle
- death
- walk
- idle_fly
- walk_fly
- jump

#### Math animation based on Molang
* * *
![](https://github.com/user-attachments/assets/60c30fee-e117-49c9-b9f5-112b579696ac)  
![](https://github.com/user-attachments/assets/fb4959c1-c9d4-4d7f-84df-f34ce18a2c03)  
* * *
You can put a math-expression in your keyframe by using Molang.
```
query.anim_time - current keyframe's animation time
```

> ### Tip 
> You can learn about Molang in [here](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/molangreference/?view=minecraft-bedrock-stable).

## Testing animation
![](https://github.com/user-attachments/assets/e4187e22-2754-4188-878f-3df9f5eb7144)  
![](https://github.com/user-attachments/assets/7aa70b41-bd43-4fc4-ab44-6363fde8f236)
* * *
If you complete your animation, you can test your animation by this command.
```
/bm test <model> <animation>
```

