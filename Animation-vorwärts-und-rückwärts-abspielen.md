```cs
using UnityEngine;

public class PlayAnimationReverse : MonoBehaviour
{
    public Animator anim;
    public bool playBackwards;

    void Update()
    {
        if(playBackwards){
            anim.speed = -1;
        }else{
            anim.speed = 1;
        }
    }
}
```

Setzt man einfach den `animator.speed` auf `-1` bekommt man folgende Fehlermeldung:

> `animator.speed = -1f; gives failure Animator.speed can only be negative when Animator recorder is enabled.`

Eine negative Animator Geschwindigkeit lässt sich über den `Multiplier`-Parameter im Animation-Clip erzielen.

![](https://www.burg-halle.de/mmvr-intern/wp-content/uploads/2023/05/animSpeed_mult_neg.png)

Dann funktioniert das folgende Script.

```cs
using UnityEngine;

public class PlayAnimationReverse : MonoBehaviour
{
    public Animator anim;
    public bool playBackwards;

    void Update()
    {
        if(playBackwards){
             anim.SetFloat("animSpeed", -1);
        }else{
            anim.SetFloat("animSpeed", 1);
        }
    }
}
```