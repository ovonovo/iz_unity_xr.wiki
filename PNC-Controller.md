# PNC-PlayerController

![](https://www.burg-halle.de/mmvr-intern/wp-content/uploads/2023/03/PlayerControllsCanvas-1024x620.png)

Der PNC und WASD Controller sind ausschließlich für die Steuerung am Desktop-PC. Für VR muss ein zweites System angelegt werden. Das kann in einer extra Szene passieren oder indem eins der beiden Systeme in der Szene temporär zu und weggeschaltet wird.

[XR-Interaction-Toolkit Dokumentation](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@2.3/manual/index.html)

![](https://www.burg-halle.de/mmvr-intern/wp-content/uploads/2023/03/grafik-2.png)

## Player Control Switch

Schaltet zwischen Screenshot Mode und Point and Click hin und her.

![](https://www.burg-halle.de/mmvr-intern/wp-content/uploads/2023/03/grafik-5.png)

C#

```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

[ExecuteInEditMode]
[RequireComponent(typeof(WASD_PlayerController))]
[RequireComponent(typeof(PNC_PlayerController))]
public class PlayerControlSwitch : MonoBehaviour
{
    public bool screenshotMode = false;
    PNC_PlayerController pnc;
    WASD_PlayerController wasd;

    // Update is called once per frame
    void Update()
    {
        if(Input.GetKeyDown(KeyCode.G)){
            screenshotMode = !screenshotMode;
        }

        pnc = GetComponent<PNC_PlayerController>();
        wasd = GetComponent<WASD_PlayerController>();

        if(screenshotMode){
            wasd.enabled = true;
            pnc.enabled = false;
        }else{
            wasd.enabled = false;
            pnc.enabled = true;
        }
    }
}
```

## PNC-PlayerController.cs

### Outline PNC-PlayerController

C#

```cs
void Start(){...}
void Update(){...}
void MovePlayer(){...}
void MouseLook(){...}
void MouseWheelMovement(){...}
void SetMarker(){...}
void SmoothLookAt(Vector3 target){...}
public void MouseOverObject(bool state){...}
public void MouseOverGround(bool state){...}
```

### Ganzes Script

C#

```cs
using UnityEngine;

public class PNC_PlayerController : MonoBehaviour
{
    [Header("Movement")]
    public float gravity = 9.81f;
    public float speed = 2;
    public Transform targetPoint;
    private Vector3 targetPointXZ;

    public Transform targetMarker;

    CharacterController controller;
    Vector3 playerVelocity;

    public float minTargetDistance = 0.5f;
    float currTargetDistance;

    bool searchTarget = false;

    [Header("Mouse Look")]
    public Camera cam;
    public Vector2 sensitivity = new Vector2(100, 100);
    public float minRotationY = -60;
    public float maxRotationY = 60;

    float verticalRot = 0;

    bool mouseOverGround = false;
    bool mouseOverObject = false;

    public Texture2D cursorTexture;

    // Start is called before the first frame update
    void Start()
    {
        controller = GetComponent<CharacterController>();
        if(cursorTexture != null)Cursor.SetCursor(cursorTexture, Vector2.zero, CursorMode.Auto); 
    }

    // Update is called once per frame
    void Update()
    {
        if(!mouseOverObject){
             if(cursorTexture != null) Cursor.SetCursor(cursorTexture, Vector2.zero, CursorMode.Auto); 
        }

        if(Input.GetMouseButton(1)){ //right mouse button
            Cursor.lockState = CursorLockMode.Locked;
            searchTarget = false;
            targetPoint.GetChild(0).gameObject.SetActive(false);
            MouseLook();
        }else{
            Cursor.lockState = CursorLockMode.None;
            if(searchTarget) MovePlayer();
            else if(!searchTarget) SetMarker();
            
            MouseWheelMovement();
        }
    }

    void MovePlayer(){
        // if (controller.isGrounded)  print("CharacterController is grounded");
        targetPointXZ = new Vector3(targetPoint.position.x, transform.position.y, targetPoint.position.z);
        currTargetDistance = Vector3.Distance(transform.position, targetPointXZ);

        if(currTargetDistance > minTargetDistance){
            targetPoint.GetChild(0).gameObject.SetActive(true);
            // print(currTargetDistance);
            // LookAt() ist zu ruppig, darum ersetzt mit SmoothLookAt()
            // transform.LookAt(targetPointXZ);
            SmoothLookAt(targetPointXZ);

            Vector3 forward = transform.TransformDirection(Vector3.forward); // local Space to World Space
            playerVelocity = forward * speed;
            playerVelocity.y -= gravity;
        } else{
            searchTarget = false;
            playerVelocity = new Vector3(0, -gravity, 0);
            targetPoint.GetChild(0).gameObject.SetActive(false);
        }
        controller.Move(playerVelocity * Time.deltaTime);

        if(Input.GetMouseButtonDown(0)){
            searchTarget = false;
        }
    }

    void MouseLook(){
        // Wenn die rechte Maustaste gedrückt wird, möchten wir uns umsehen
        // auf der vertikalen Achse drehen wir die Cam, auf der horizontalen den Player
        float mouseX = Input.GetAxis("Mouse X") * sensitivity.x * Time.deltaTime;
        float mouseY = Input.GetAxis("Mouse Y") * sensitivity.y * Time.deltaTime;

        verticalRot -= mouseY;
        verticalRot = Mathf.Clamp(verticalRot, minRotationY, maxRotationY);

        // print("mouse is looking");
        // dreht den Player nach links und rechts
        transform.Rotate(Vector3.up * mouseX);
        // dreht die Cam nach oben und unten
        cam.transform.localRotation = Quaternion.Euler(verticalRot, 0f, 0f); 
    }

    void MouseWheelMovement(){
        // scroll faster on pressing shift
        float scrollspeed;
        if (Input.GetKey(KeyCode.LeftShift)) scrollspeed = speed * 5;
        else scrollspeed = speed;
        
        // move foward and backwards on scroll
        if(Input.GetAxis("Mouse ScrollWheel") > 0){
            Vector3 forward = transform.TransformDirection(Vector3.forward); // local Space to World Space
            playerVelocity = forward * scrollspeed;
            playerVelocity.y -= gravity;
        }else if(Input.GetAxis("Mouse ScrollWheel") < 0){
            Vector3 forward = transform.TransformDirection(Vector3.forward); // local Space to World Space
            playerVelocity = forward * -scrollspeed;
            playerVelocity.y -= gravity;
        }else{
            playerVelocity = new Vector3(0, -gravity, 0);
        }
        controller.Move(playerVelocity * Time.deltaTime);
    }

    void SetMarker(){
        if(mouseOverGround){
            Vector3 mousePos = Input.mousePosition;
            Ray castPoint = cam.ScreenPointToRay(mousePos);
            RaycastHit hit;

            if(Input.GetMouseButton(0)){
                targetMarker.GetChild(0).gameObject.SetActive(true);
                if (Physics.Raycast(castPoint, out hit, Mathf.Infinity))
                {
                    targetMarker.transform.position = hit.point;
                }
            }else if(Input.GetMouseButtonUp(0)){
                targetPoint.transform.position = targetMarker.transform.position;
                targetMarker.GetChild(0).gameObject.SetActive(false);
                searchTarget = true;
            }
        }
    }

    void SmoothLookAt(Vector3 target){
        var targetRotation = Quaternion.LookRotation(target - transform.position);
        transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, 5 * Time.deltaTime);
        controller.Move(playerVelocity * Time.deltaTime);
    }

    public void MouseOverObject(bool state){
        mouseOverObject = state;
    }

    public void MouseOverGround(bool state){
        mouseOverGround = state;
    }
}
```

## MouseDetection

![](https://www.burg-halle.de/mmvr-intern/wp-content/uploads/2023/05/Cursor_Settings_2.png)

### MouseOverObject.cs

![](https://www.burg-halle.de/mmvr-intern/wp-content/uploads/2023/03/grafik-4.png)

Sendet an den `PNC-PlayerController`, wenn über ein Object gehovert, es geklickt oder es gezogen wird (dragged).

C#

```cs
using UnityEngine;

public class MouseOverObject : MonoBehaviour
{
    [Tooltip("Das GO mit dem PNC-PlayerController hier rein ziehen")]
    public PNC_PlayerController pncPlayerController;
    [Tooltip("wenn kein extra Cursor verwendet werden soll")]
    public Texture2D cursorOverObjectTexture;
    
    CursorMode cursorMode = CursorMode.Auto;
    Vector2 hotSpot = Vector2.zero;

    void OnMouseEnter()
    {
        if(!pncPlayerController.mouseDraggingFromObject) Cursor.SetCursor(cursorOverObjectTexture, Vector2.zero, CursorMode.Auto);
    }

    void OnMouseOver()
    {
        pncPlayerController.MouseOverObject(true);
    }

    void OnMouseExit()
    {
       pncPlayerController.MouseOverObject(false);
    }

    void OnMouseDrag()
    {
        pncPlayerController.MouseDragOverObject(true);
    }

    void OnMouseUp()
    {
        pncPlayerController.MouseDragOverObject(false);
    }
}
```

### MouseOverGround.cs

Sendet an den `PNC-PlayerController`, dass die Maus über dem Boden ist.

```cs
using UnityEngine;

public class MouseOverGround : MonoBehaviour
{
    public PNC_PlayerController player;

    void OnMouseOver()
    {
        player.MouseOverGround(true);
    }

    void OnMouseExit()
    {
       player.MouseOverGround(false);
    }
}
```

### MouseDetectionHover

Löst ein Event aus, wenn die Maus über das Object hovert.

C#

```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Events;

public class MouseDetection : MonoBehaviour
{
    public UnityEvent MouseEnter;
    public UnityEvent MouseExit;

    void OnMouseOver()
    {
        MouseEnter.Invoke();
    }

    void OnMouseExit()
    {
        MouseExit.Invoke();
    }
}
```

### MousedetectionOnClick

![](https://www.burg-halle.de/mmvr-intern/wp-content/uploads/2023/03/grafik-3.png)

Löst ein Event aus, wenn es angeklickt wird.

C#

```cs
using UnityEngine;
using UnityEngine.Events;

public class MouseDetectionOnClick : MonoBehaviour
{
    public UnityEvent MouseClickedOnObject;

    void OnMouseOver()
    {
        if (Input.GetMouseButtonDown(0))
        {
            MouseClickedOnObject.Invoke();
        }
    }
}
```

## WASD Player Controller

Wird im Screenshot Mode verwendet. Hat auch die Screenshot Funktion. Legt dazu einen Ordner Screenshots im Projekt-Ordner an.

Markdown

```
Project/
├─ .../
├─ Assets/
├─ Screenshots/
│  ├─ Screenshot_21-05-2026-12-08-23.png
│  ├─ Screenshot_21-05-2026-12-08-29.png
├─ Library/
├─ .../
```

C#

```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class WASD_PlayerController : MonoBehaviour
{
    // Controller für den Screenshot Modus
    public float gravity = 9.81f;
    public float speed = 2;

    CharacterController controller;
    Vector3 playerVelocity;

    [Header("Mouse Look")]
    public Camera cam;
    Vector3 camStartHeight;
    public Vector2 sensitivity = new Vector2(100, 100);
    public float minRotationY = -60;
    public float maxRotationY = 60;
    float xRot = 0;

    // Start is called before the first frame update
    void Start()
    {
        controller = GetComponent<CharacterController>();
        Cursor.lockState = CursorLockMode.Locked;
        camStartHeight = cam.transform.position;
    }

    // Update is called once per frame
    void Update()
    {
        MouseLook();
        MovePlayer();

        if(Input.GetKeyDown(KeyCode.B)){
            TakeScreenshot();
        }
    }

    void MouseLook(){
        float mouseX = Input.GetAxis("Mouse X") * sensitivity.x * Time.deltaTime;
        float mouseY = Input.GetAxis("Mouse Y") * sensitivity.y * Time.deltaTime;

        xRot -= mouseY;
        xRot = Mathf.Clamp(xRot, minRotationY, maxRotationY);

        // Drehung des Bodys nach links und rechts
        transform.Rotate(Vector3.up * mouseX);
        // Drehung der Kamera auf und ab
        cam.transform.localRotation = Quaternion.Euler(xRot, 0, 0);
    }

    void MovePlayer(){
        float x = Input.GetAxis("Horizontal");
        float z = Input.GetAxis("Vertical");
        bool up = Input.GetKey(KeyCode.Q);
        bool down = Input.GetKey(KeyCode.E);
        bool reset = Input.GetKeyDown(KeyCode.R);

        // calculate move direction
        Vector3 move = (transform.forward * z) + (transform.right * x);

        playerVelocity = move * speed * Time.deltaTime;
        playerVelocity.y += (-gravity) * Time.deltaTime;
        controller.Move(playerVelocity);

        // rise and lower cam for screenshots
        if(up){
            cam.transform.position += Vector3.up * 0.02f;
        }else if(down){
            cam.transform.position -= Vector3.up * 0.02f;
        }
        if(reset){
            cam.transform.position = camStartHeight;
        }
    }

    void TakeScreenshot(){
        string timeStemp = System.DateTime.Now.ToString("dd-MM-yyyy-HH-mm-ss");
        string fileName = "Screenshot_" + timeStemp + ".png";
        // string pathToSave = Application.persistentDataPath + "/Screenshots/" + fileName;  
        string pathToSave = "Screenshots/" + fileName;  

        ScreenCapture.CaptureScreenshot(pathToSave);
        print("Took screenshot");
    }
}
```

## GrabSlider

Lässt und ein Object nach links und rechts verschieben und sendet einen float-Wert an ein Animator-Component.

![](https://www.burg-halle.de/mmvr-intern/wp-content/uploads/2023/05/GrabSlider_min_max.png)

C#

```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Events;

public class GrabSlider : MonoBehaviour
{
    public Animator anim;

    public float slideSpeed = 1;
    public float minPosX = -1f; // Minimale X-Position des Griffs
    public float maxPosX = 1f;  // Maximale X-Position des Griffs

    private Transform handle;
    private Vector3 startPos;
    private float currPos;

    private void Start()
    {
        handle = transform.GetChild(0);
        startPos = handle.localPosition;
    }

    private void OnMouseDrag()
    {
        float slidePosition = Input.GetAxis("Mouse X") * slideSpeed;

        float newPosX = Mathf.Clamp(handle.localPosition.x + slidePosition, minPosX, maxPosX);
        handle.localPosition = new Vector3(newPosX, handle.localPosition.y, handle.localPosition.z);

        currPos = Map(handle.localPosition.x, minPosX, maxPosX, 0, 1);
        anim.SetFloat("Blend", currPos);
    }

    private float Map(float OldValue, float OldMin, float OldMax, float NewMin, float NewMax)
    {
        float OldRange = (OldMax - OldMin);
        float NewRange = (NewMax - NewMin);
        float NewValue = (((OldValue - OldMin) * NewRange) / OldRange) + NewMin;
        float ClampValue = Mathf.Clamp(NewValue, NewMin, NewMax);
        return ClampValue;
    }
}
```