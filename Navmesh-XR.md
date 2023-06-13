# Navmesh XR

## Setup Navmesh

![](https://blog.olivervonzweydorff.de/assets/interaktive-szenarien/Navmesh_XR/img/OpenNavWindow.png)

Objekte, die als Navigationsfläche dienen sollen auswählen und im Navigation Fenster auf `Bake` klicken.

![](https://blog.olivervonzweydorff.de/assets/interaktive-szenarien/Navmesh_XR/img/BakeNavmesh.png)

Obstacles (Hindernisse) können erstellt werden. Die `Navmesh Agents` werden dann darum gehen. Oben sieht man wie man mit `carve` etwas Abstand zum Obstacle erstellen kann.

![](https://blog.olivervonzweydorff.de/assets/interaktive-szenarien/Navmesh_XR/img/obstacles.png)

Nun können wir Coden. Die Tiere bekommen ein Script `NavmeshTierController`. Die Bälle (navBall) bekommen ein Script `SetAsTierTarget`. Dieses sendet an einen `NavmeshTierController` ein Signal, wenn es es nah genug heran kommt. Die entsprechende Distanz bestimme ich einfach mit einem Trigger-Collider.

![](https://blog.olivervonzweydorff.de/assets/interaktive-szenarien/Navmesh_XR/img/triggerCollider.png)

Das Tier hat einen Animator.

![](https://blog.olivervonzweydorff.de/assets/interaktive-szenarien/Navmesh_XR/img/TierAnimator.png)

![](https://blog.olivervonzweydorff.de/assets/interaktive-szenarien/Navmesh_XR/img/Animator.png) Die Balls bekommen noch ein `XRGrabInteractable` und werden auf den Layer `Interactable gesetzt`. Die Tiere haben das Tag `Tier`.

![](https://blog.olivervonzweydorff.de/assets/interaktive-szenarien/Navmesh_XR/img/navball_layer.png) ![](https://blog.olivervonzweydorff.de/assets/interaktive-szenarien/Navmesh_XR/img/tier_tag.png)

```md
TIER (Tag: "Tier")
├── COMPONENTS
│   ├── Transform
│   ├── Nav Mesh Agent
│   ├── NavMesh Tier Controller (Script)
│   └── BoxCollider
└── CHILD tier
    ├── COMPONENTS
    │   ├── Transform
    │   └── Animator
    ├── CHILD Animal_Body
    └── CHILD Armature
```

```md
navBall (Layer: "Interactable)
├── COMPONENTS
│   ├── Transform
│   ├── Sphere Collider
│   ├── Rigidbody
│   ├── SetAsTierTarget
│   └── XR Grab Interactable
└── CHILD TRIGGER AREA
    └── COMPONENTS
        └── Sphere Collider: IsTrigger
```

## Navmesh Controller

```cs
using UnityEngine;
using UnityEngine.AI;

// https://docs.unity3d.com/ScriptReference/AI.NavMeshAgent.html

public class NavmeshTierController : MonoBehaviour
{
    public Transform goal;
    NavMeshAgent agent;
    public Animator anim;
    int animLayer = 0;
    public bool moveToDestination;
    bool isWalking;
    bool startEating;
    bool isEating;
    public bool isWaiting = true;

    void Start () {
        agent = GetComponent<NavMeshAgent>();
    }

    // Update is called once per frame
    void Update()
    {
        if(goal == null){
            ResetBools();
        }

        if(moveToDestination) {
            agent.destination = goal.position; 
            anim.SetBool("walk", true);
            anim.SetBool("eat", false);
            isWaiting = false;

            if (agent.velocity.magnitude > 0.01) isWalking = true;
            float goalScale = goal.localScale.x/2;
            float myScale = transform.localScale.x/2;
            if (agent.remainingDistance <= goalScale+myScale && isWalking)
            {
                moveToDestination = false;
                anim.SetBool("eat", true);
                anim.SetBool("walk", false);
                isWalking = false;
                startEating = true;
            }
        }

        if(isPlaying(anim, "Armature_eat") && startEating) {
            startEating = false;
            isEating = true;
        }

        if (!isPlaying(anim, "Armature_eat") && isEating) {
            anim.SetBool("eat", false);
            isWalking = false;
            isEating = false;
            EatBall();
            print("now destrox");
        }
    }

    public void EatBall() {
        Destroy(goal.gameObject);
        isWaiting = true;
    }

    void ResetBools(){
        moveToDestination = false;
        isWaiting = true;
        isWalking = false;
        startEating = false;
        isEating = false;
        anim.SetBool("walk", false);
        anim.SetBool("eat", false);
    }

    bool isPlaying(Animator anim, string stateName) {
        bool isName = anim.GetCurrentAnimatorStateInfo(animLayer).IsName(stateName);
        float nTime = anim.GetCurrentAnimatorStateInfo(animLayer).normalizedTime;

        if (isName && nTime < 1.0f) return true;
        else return false;
    }
}
```



## SetAsTierTarget

```cs
using UnityEngine;

public class SetAsTierTarget : MonoBehaviour
{
    void OnTriggerStay(Collider col)
    {
        if(col.CompareTag("Tier")){
            NavmeshTierController thisTNC = col.gameObject.GetComponent<NavmeshTierController>();
            if(thisTNC.isWaiting){
                thisTNC.goal = transform;
                thisTNC.moveToDestination = true;
            }
        }
    }
}
```

![](https://blog.olivervonzweydorff.de/assets/ICONS/arrow-right.svg)

Gliederung

- [Setup Navmesh](https://blog.olivervonzweydorff.de/interaktive-szenarien/Navmesh_XR#page-toc-0)
- [Navmesh Controller](https://blog.olivervonzweydorff.de/interaktive-szenarien/Navmesh_XR#page-toc-1)
- [SetAsTierTarget](https://blog.olivervonzweydorff.de/interaktive-szenarien/Navmesh_XR#page-toc-2)