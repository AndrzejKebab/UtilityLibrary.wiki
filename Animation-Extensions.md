# Animation Extensions

The **Animation Extensions** in this utility library provide a range of methods to enhance your animations in Unity. These extensions simplify the process of working with animations, making it easier to implement smooth, dynamic transitions in your projects.

## [Extension Methods](#extension-methods)
   - [Play Animation](#play-animation)
   - [Stop Animation](#stop-animation)
   - [Pause Animation](#pause-animation)
   - [Resume Animation](#resume-animation)
   - [Is Playing](#is-playing)

## Extension Methods

### Play Animation

```csharp
public static void PlayAnimation(this Animator animator, string animationName)
```

Plays the specified animation on the given animator.

- `animator`: The Animator component where the animation will be played.
- `animationName`: The name of the animation to play.

#### Example

```csharp
public class PlayExample : MonoBehaviour
{
    public Animator animator;

    void Start()
    {
        animator.PlayAnimation("Run");
    }
}
```

### Stop Animation

```csharp
public static void StopAnimation(this Animator animator, string animationName)
```

Stops the specified animation on the given animator.

- `animator`: The Animator component where the animation will be stopped.
- `animationName`: The name of the animation to stop.

#### Example

```csharp
public class StopExample : MonoBehaviour
{
    public Animator animator;

    void StopRunning()
    {
        animator.StopAnimation("Run");
    }
}
```

### Pause Animation

```csharp
public static void PauseAnimation(this Animator animator)
```

Pauses all animations on the given animator.

- `animator`: The Animator component where the animations will be paused.

#### Example

```csharp
public class PauseExample : MonoBehaviour
{
    public Animator animator;

    void PauseAllAnimations()
    {
        animator.PauseAnimation();
    }
}
```

### Resume Animation

```csharp
public static void ResumeAnimation(this Animator animator)
```

Resumes all paused animations on the given animator.

- `animator`: The Animator component where the animations will be resumed.

#### Example

```csharp
public class ResumeExample : MonoBehaviour
{
    public Animator animator;

    void ResumeAllAnimations()
    {
        animator.ResumeAnimation();
    }
}
```

### Is Playing

```csharp
public static bool IsPlaying(this Animator animator, string animationName)
```

Checks if the specified animation is currently playing on the given animator.

- `animator`: The Animator component where the animation status will be checked.
- `animationName`: The name of the animation to check.

#### Example

```csharp
public class IsPlayingExample : MonoBehaviour
{
    public Animator animator;

    void Update()
    {
        if (animator.IsPlaying("Jump"))
        {
            Debug.Log("Jump animation is playing.");
        }
    }
}
```