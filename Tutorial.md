## How To Use

| **Variable** | **Preview** |
|-------------|-------------|
| Setting 👾 Debug to true will show how the animations will look in the editor as well as the location the player will be at each point of the logic <br><br> 👾 Debug Preview will change the previewed animation based on what you select from the dropdown| ![GIF 1-6-2025 3-28-04 PM](https://github.com/user-attachments/assets/30ca2b38-fb4a-4d36-95d9-afcfb30d6ade) |
| Sit Type consists of 2 options <br><br> - Use Timeline will smoothly move the character from start (standing) to the end (sitting) <br><br> - In Place will have the character sit down and stand up in one place | <p align="center"> ![image](https://github.com/user-attachments/assets/5cb2e66d-6610-4896-925a-5e6115d2cd45) |
| Chair Mesh allows you to change the mesh used for the chair<br><br> If you leave it empty, you can have the character sit on the floor! | <p align="center"> ![image](https://github.com/user-attachments/assets/9ee32c6a-b847-4df3-9f94-31729d57531f)|
|Position Root Location will offset all the location of all position cubes|<p align="center">![image](https://github.com/user-attachments/assets/8193a56b-7e7c-4653-a742-312418cacbbd)|
|Position Root Rotation will offset all the position cubes rotations|<p align="center">![image](https://github.com/user-attachments/assets/f9663cd3-e87a-48a8-a8dc-28505232b665)|
|Timeline Sit Down Rate will change the rate at which the timeline & animation to sit down plays|<p align="center">![image](https://github.com/user-attachments/assets/61d6f812-ab8c-475f-9268-57c32e3ae93f)|
|Timeline Stand Up Rate will change the rate at which the timeline & animation to stand up plays|<p align="center">![image](https://github.com/user-attachments/assets/990d769f-dcfa-4537-87ab-4d6ec39d9d6d)|
|Animation Sit Down specifies the animation used when sitting down|<p align="center">![image](https://github.com/user-attachments/assets/02542320-fcfd-4c67-a20d-84f39c92531e)|
|Animation Stand Up specifies the animation used when standing up|<p align="center">![image](https://github.com/user-attachments/assets/ee87ef9a-9437-4369-8417-67d9872b633f)|
|Animation Sitting Loop specifies the looping animation used when sitting|<p align="center">![image](https://github.com/user-attachments/assets/3173bc75-4d0f-4766-8b95-c549af322b7a)|



### Position Cubes

If using timeline, then the player will smoothly move between the blue, red, & gold cubes when sitting down & getting up

| **Property** | **Preview** |
|-------------|-------------|
|- 1. Blue is where the player starts standing, before moving to the red cube to sit<br><br>- 2. Red is where the player will be sitting<br><br>- 3. Gold is where the player will be standing<br><br><br>- The white cube is where the player looks at when sitting<br><br>So if your character is sitting back into the chair, you want this in front of the chair|![image](https://github.com/user-attachments/assets/abaf60ec-8771-4fa4-a209-59d813a67457)|





## Integration

Once you add the asset to your project, do the following:

### 1. Add "Chair Component" to your character

|![image](https://github.com/user-attachments/assets/953bf82c-bc5d-49f6-b893-cd49dd5efd91)|![image](https://github.com/user-attachments/assets/29ea5399-d558-4898-94f1-a207be3ff4e7)|
|---|---|

### 2. Copy inputs from BP_SitInChair_Player and paste them to your character's blueprint

|![image](https://github.com/user-attachments/assets/ed5d32c1-8b8a-44a3-bbc1-9baafa5b5fac)|<img width="400" alt="COMBAT COMPONENT (1)" src="https://github.com/user-attachments/assets/33f30811-db5f-4e84-9c38-48ba71a3438a">|
|---|---|

### 3. Open the blue skeletons below and set each other for compatibility

|![image](https://github.com/user-attachments/assets/8b67fc3f-8082-4b7a-a5f1-5cba82c4f595)|![image](https://github.com/user-attachments/assets/caea2b71-13a6-45f6-b72c-22d0a0e88683)|
|---|---|

![image](https://github.com/user-attachments/assets/92ebd1f2-7061-4a2c-a1a2-d881aff53789)

#### 📝 Note 📝  

Notice that SKEL_SitInChair_UE4 has 2 compatible skeletons because by default animations are set to the UE4 skeleton, but work with the asset's UE5 skeleton since it was added

By adding the default Third Person Template skeleton (or whichever skeleton you're using with matching bones) you are now able to use the animations with your character without retargetting

![image](https://github.com/user-attachments/assets/9edba9d3-711f-4bae-a4d6-0e4ac6ee8711)





