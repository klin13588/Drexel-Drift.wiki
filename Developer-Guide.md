#### **Unity Base System Requirements**

![image](https://user-images.githubusercontent.com/116600754/197659314-1ac1e170-a680-4e5f-a99e-a798dfc175bd.png)
![image](https://user-images.githubusercontent.com/116600754/197659327-d0a24188-7001-47e4-a4e1-746a61f302fb.png)
---

**TracksWithTimer.CS** : This script is applied to a vehichle and tracks the users collisions with the checkpoints. Their is then a live timer displayed with the users lap time, when the user collides with all the correct checkpoints, a finishline screen is then prompted with all time best lap time. On this finishline screen the user will also be able to select different options like returning to the main menu.

**MusicManager.CS** : This is the music manager for the game which takes in audio sources as a serialized field and loops through the music array in a random order.

**VolumeSlider.CS** : The music audio can be lowered within the game using the audio manager script. A UI element slider value is referenced which updates internally the volume of the music.

**MainMenu.cs:** This script changes scene within the Unity File. This is done by using the built in Unity Method setActiveScene(). Using this method you insert the wanted scene into the “()”, which will ultimately direct you to the specified scene.

---

#### Car Dynamics System Manual

_Speedometer:_ Open Source Software <https://github.com/TheDeveloper10/Unity-Speedometer>

**Car Controller**

Filename: CarControllerFinalUpdate.cs

Language: C#

Overview: \
The car controller originally started off referencing an open source “simple car controller”:<https://www.youtube.com/watch?v=Z4HA8zJhGEk> but has been modified beyond recognition.

In the inspector, the developer is asked to serialize the following unique dyanmics: Engine braking (decelerationConstant) Motorforce Brakeforce MaxSteerAngle Top speed Gearing intervals (array) Audio coefficient (pitch modifier) Backfire coefficient(pitch modifier)

Furthermore, the developers are asked to serialize trackable fields: Wheel colliders Wheel meshes (Transform) Vehicle Rigidbody Component Audio Source Components “Location” components, which track the Backfire particles.

The cars are also dependent on game empty prefabs: NewSkidSound (tire smoke and tire sound empty) Headlights/Taillights Backfire (Audio Empty)

**Functions**

_Driver Functions_

**Update()**

Calls Backfire(); per frame

**FixedUpdate()**

Calls per physics update (attempt per frame)

* GetInput()
* HandleMotor()
* HandleSteering()
* UpdateWheels()
* CarSpeed()
* PlayAudio()
* EngineBraking()

#### User Defined Functions

**HandleMotor()**

Caps top speed Applies motorforce if vehicle is not at the top speed Calls ApplyBraking() if either of the brake buttons (negative vertical input AND/OR spacebar) are detected

**HandleSteering()**

Transforms the position of the WheelColliders based on input

**UpdateWheels()**

Transforms the position of all wheel mesh based on the position and orientation of the WheelColliders (calls UpdateSingleWheel()

**UpdateSingleWheel()**

Transforms the position of one wheel mesh based on the position and orientation of the WheelCollider

**ApplyBraking()**

Sets the brakeforce of the wheelcolliders to currentBrakeForce; variable depends on whether or not isBraking boolean is true or false

**GetInput()**

Assign variables to Unity-read input values

**CarSpeed()**

Tracks the velocity of the Rigidbody

**PlayAudio()**

Has array function within in that needs to be serialized with speeds the car “shifts” at Scales engine audio pitch based on arbitrary constant and the distance between each gear

**Backfire()**

Plays and emits backfire (flame) particles when throttle disengages above a current speed (typically past first gear for most cars)

**EngineBraking()**

Allows the deceleration constant to take effect if the driver is not on the gas or brakes

Adding Functions To add new functionality to the car controller, add functions below the preexisting functions that are not driver functions (Update() and FixedUpdate()). This is completely stylistic, as C# is a compiled language and does not require you to actually order the functions in such a way so that they exist at runtime.

Most relevant variable names will be at the top of the script, and any variables that must be inspected or referenced should be declared at the top of the script. Local variables are and will be useful for monitoring purposes.

#### Additional Scripts

**Destroy**

Destroys an object after a certain amount of time

#### Camera/Spawning System Manual

**CameraFollowFOVUpdate**

Filename: cameraFollowFOVUpdate.cs

Language: C#

Camera tracks the car position when spawned on the track.

Driver Functions

**Awake()** \
Reads PlayerPref for selected vehicle, changes the camera offset settings based on selected car

* FixedUpdate()
* HandleTranslation()
* HandleRotation()
* WarpCamera()

#### **User Defined Functions:**

**HandleTranslation()**

Updates camera position based on target (Transform)

**HandleRotation()**

Updates camera orientation based on target (Transform)

**WarpCamera()**

Updates camera field-of-view based on speed of target (Rigidbody)

**SpawnScript**

Filename: spawnScript.cs

Language: C#

Script that manages the camera assignment for the cars on each track.

No built in functions; simply procedural: Reads playerPrefs for selected car so that it can be set active at the start line Assigns camerafollow to Transform and Rigidbody components of the car Enables the scripts after assigning the targets

---

#### Visual Novel Manual

TMP Updater

Filename: textEditor.cs

Language: C#

Reads from a file and convert the contents of the file into a list

#### Driver Functions

**Update()**

When space is pressed, the page index goes up, when the “z” key is pressed, the index goes down

**User Defined Functions**

**updateText()**

Access the contents of a file from a given file path, and then create a list that is the separated version of the text file, and then set the textbox’s contents to the index of the list.

Sprite Updater Filename: spriteEditor.cs Language: C#

Reads from a file and convert a sprite to a desired sprite

#### Driver Functions

**Update()**

When space is pressed, the page index goes up, when the “z” key is pressed, the index goes down

#### User Defined Functions

**updateCurrentSprite()**

Access the contents of a file from a given file path, and then create a list that is the separated version of the text file, and then run a changeIcon function with the given content of the line

**changeIcon()**

Changes the sprite object’s content given the parameter