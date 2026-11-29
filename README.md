# AnimatedTextureRect

![icon](AnimatedTextureRect.svg) Animated version of Godot's node TextureRect, that can take a SpriteFrames and display its animations similarly to AnimatedSprite2D.

Written to be as close as possible to TextureRect, though it is written from scratch and does not inherit TextureRect

> [!WARNING]
> This addon is unfinished! It currently works well enough, although there's no playback functionality. Frames only get drawn when `frames` is changed, so the best way to currently use it is through AnimationPlayer.<br/>
> The second only missing feature is some expand / stretch modes like `Fit Width/Height Proportional` or `Keep Aspect Covered`.
>
> The addon will be posted into Godot's Asset Store once in a more finished state.
