Here is where we explain what each component does and how to use it. With this knowledge it should give a solid basis to put together some really interesting features in your maps. With a lot of patience and a ton off work its possible to go from making a map, to a full career mode.
___

### Random Spawnpoint 

This component allows the map creator to place multiple SpawnPoints in their map. When the map is loaded the player randomly spawns to one of these SpawnPoints. 

Imagine if this was used on a large map Such as Easy Day High, or DTLA. Spawning in at a random location rather than the 2 ledges at EDHS or the rail at DTLA, could add more variety and help keep spawning into these maps fresh. You could also combine this with some of the other components to randomise map layouts, or challenges.

**How To Use**

**_-Step 1._**  Create an Empty GameObject in your hierarchy and name it "Random SpawnPoints", then add the "Random SpawnPoints" component to it in the inspector. 

![image](https://user-images.githubusercontent.com/99989323/160445157-a0cedf2f-07b7-49da-a1b6-6e0a2a090be7.png)

**_-Step 2._**  Create a SpawnPoint with the "SpawnPoint Tag". Duplicate the SpawnPoint object to the required amount you would like (I have made 4 SpawnPoints) and place in locations around your map, where you would like the player to spawn. Make these Spawnpoints children of the "Random SpawnPoints" Gameobject.

![image](https://user-images.githubusercontent.com/99989323/160451120-72cea7cf-7817-4420-acf1-58a844bfbd0b.png)

**_-Step 3._**  Select the "Random SpawnPoints" gameobject in the hierarchy. Then in the inspector on the component drag "SpawnPoint(1)" gameobject into the SpawnPoint input. Next on the SpawnPoint List, in the "Size" box type the amount of spawnpoints you have and press enter. You will now have a number of slots to place your spawnpoints. Drag all of your "SpawnPoint" GameObjects into the boxes. Even though you have already dragged "SpawnPoint(1)" into the slot above this list, you will need to add it here too. 

![image](https://user-images.githubusercontent.com/99989323/160452549-e355aa69-bf12-4af6-ac28-8b292aa0f413.png)

Now each time you load into the map, you will randomly spawn at one of these locations.

___

### Stop On Trigger

This component allows the map creator to place a trigger that will stop the skater from moving for a set amount of time.

This is a useful tool if you want to stop the skater from moving whilst interacting with an NPC. Also useful if you cut from gameplay to an animated cutscene and don't want to hear the sound of the skater moving around whilst the cutscene is playing.

**How To Use**

**_-Step 1._**  Create a 3D object to use as a trigger and place in the map where you wish the player to stop. Name this gameobject "Player Stop Trigger". In the inspector turn off the mesh renderer and check "Is Trigger" on the collider component.

![image](https://user-images.githubusercontent.com/99989323/160484285-5c4ea2d0-914d-44b8-8e2b-ff9e47988262.png)

**_-Step 2._** Add the "Stop On Trigger" component to the "Player Stop Trigger" object. In the inspect set the "Time To Freeze" in the required seconds you wish for the skater to be static. 

![image](https://user-images.githubusercontent.com/99989323/160485332-25faf623-d552-4b20-9294-74ec6a7faab8.png)

The skater will now stop for the set amount of time when he enters the trigger.

___

### Respawn On Trigger

This component allows the map creator to place a trigger, that when the skater enters will return to their session marker.

This is a useful tool to stop the player going into an area they shouldn't. An example being if the player is going out of the bounds of the map, they can be returned to their session marker.

**How To Use**

**_-Step 1._**   Create a 3D object to use as a trigger and place in the area you don't want the player to go, scale the object as required. Name this gameobject "Respawn Trigger". In the inspector turn off the mesh renderer and check "Is Trigger" on the collider component.

![image](https://user-images.githubusercontent.com/99989323/160504578-060d2c08-a80e-413e-baf9-58ebb9f8eb53.png)

**_-Step 2._** Add the "Respawn On Trigger" component to the "Respawn Trigger" object.

![image](https://user-images.githubusercontent.com/99989323/160504887-4305eabd-b703-4f81-b6c3-19f6a42533f0.png)

The skater will now return to their session marker when they enter the trigger.

___

### Teleport Player On Trigger

This component allows the map creator to place a trigger that will will teleport the skater from its current location, to a new location determined by the map creator. 

This is a useful tool if you want to get the skater to areas without having to use the pin dropper. An example would be a big map that has bustops, that when the skater goes to a bustop it gets teleported to another bustop, elsewhere in the map.

**How To Use**

**_-STEP 1._**  Create a 3D object to use as a trigger and place in the map where you wish the player to teleport from. Name this gameobject "Teleport Player Trigger". In the inspector turn off the mesh renderer and check "Is Trigger" on the collider component. Add the "TeleportPlayerOnTrigger" component.

![image](https://user-images.githubusercontent.com/99989323/160512616-9d8990a2-d2fe-431f-a699-f97092c6c2e0.png)

**_-STEP 2._**  In your hierarchy create a new empty gameobject and name it "Teleport Spawn Location". Position this gameobject like you would for a SpawnPoint (**do not** give this a SpawnPoint tag) where you would like the skater to teleport to. I have postioned it on top of this building.

![image](https://user-images.githubusercontent.com/99989323/160513544-5aae97c6-66e2-4c2e-a5ad-849292214ba6.png)

**_-STEP 3._**  Select your "Teleport Player Trigger" in your hierarchy. In the inspector you will see an option to place a gameobject into the "Teleport Player On Trigger" component, into the "Location To Teleport" slot. Now drag the "Teleport Spawn Location" gameobject from the hierarchy into the "Location To Teleport" slot in the inspector.

 ![image](https://user-images.githubusercontent.com/99989323/160513806-83db2c6d-e696-40f4-8b63-056f8f69f205.png)

Now when you play this map in game the skater will teleport to the building roof when he skates into the trigger. 

___
   
### Random Teleport On Trigger

This component allows the map creator to place a trigger that will teleport the skater from its current location, to a new "random" location determined by the map creator. 

This is a useful tool if you want to get the skater to teleport to random areas without having to use the pin dropper. An example would be the skater makes a lucky dip choice on what area to unlock next in the map.

**How To Use**

**_-STEP 1._**  Create a 3D object to use as a trigger and place in the map where you wish the player to teleport from. Name this gameobject "Random Teleport Trigger". In the inspector turn off the mesh renderer and check "Is Trigger" on the collider component. Add the "RandomTeleportOnTrigger" component.

![image](https://user-images.githubusercontent.com/99989323/161389742-ab287cf2-9604-4ec7-ac0c-38f9878f621b.png)

**_-STEP 2._**  In your hierarchy create a new empty gameobject and name it "Random Teleport Location". Position this gameobject like you would for a SpawnPoint (**do not** give this a SpawnPoint tag) where you would like the skater to teleport to. Duplicate this gameobject as many times as you wish (I have 3 random teleport locations) and place where you would like the skater to teleport to. 

![image](https://user-images.githubusercontent.com/99989323/161392918-9776cdf8-e6b8-492c-804e-cfa4b4ea1115.png)

**_-STEP 3._**  Select your "Random Teleport Trigger" in your hierarchy. In the inspector you will see a drop down option called "TP Locations". Clicking this will present a text field (Size), here is where you type the number of "Random Teleport Locations". Now drag the "Random Teleport Location" gameobjects from the hierarchy into the newly created "TP Location" slots in the inspector.

![image](https://user-images.githubusercontent.com/99989323/161393208-6e673332-d702-465f-9d7b-7d64c524c976.png)

Now when you play this map in game the skater will teleport to one of the random locations when he skates into the trigger.
___

### Disable In Replay

This component allows the map creator to have specific objects hidden during replays.

This is a useful tool if you have triggers in your maps that are very visible, such as a glowing marker to show the skater where a trigger is. But you don't want that trigger to be visible whilst filming a clip with the replay editor.

**How To Use**

**_-Step 1._**  Add the "Disable In Replay" component to the gameobject you wish to hide from replays 

![image](https://user-images.githubusercontent.com/99989323/161397475-bec4dbf7-b20a-47b6-a44c-6c06a45fc76b.png)

___

### Track Rigidbodies In Replays

This component allows the map creator to have gameobjects with rigidbodies attached that will work in replays as they do during normal gameplay.

This is a useful tool if you want to have gameobjects that can move in the map and want to appear in replays. An example would be some bottles on a ledge that would fall and roll on the floor if the skater would collide with them.


**How To Use**

**_-Step 1._**  Add the "Track Rigidbodies In Replays" component to the gameobject with a rigidbody you wish to appear in replays. 

![image](https://user-images.githubusercontent.com/99989323/161398374-68f992bb-dd1f-4615-ae5b-348081769936.png)

Now when you hit this ball in game, it will roll around in replays 

___

### Set Random Objects Active

This component allows the map creator to place a trigger that will "set active" (turn on) a random gameobject that the map creator has included in the map but is not visible to the player.

This is a useful tool if you want to give the player a random selection of game objects. An example would be an indoor skate park that has a trigger to activate different layouts. 

**How To Use**

**_-STEP 1._**  Create a 3D object to use as a trigger and place in the map where you wish the player to turn on random game objects. Name this gameobject "Random Active Trigger". In the inspector turn off the mesh renderer and check "Is Trigger" on the collider component. Add the "SetRandomObjectsActive" component.

![image](https://user-images.githubusercontent.com/99989323/161402436-dbdf6f40-52cb-4cfa-b4c9-036234d56970.png)

**_-STEP 2._**  In your hierarchy select the "Random Active Trigger" gameobject. Go to the inspector, click the game objects drop down arrow on the "SetRandomObjectsActive" component. In the "size" text field type the number of gameobjects that you will use to have a random selection from. 

![image](https://user-images.githubusercontent.com/99989323/161402777-d271b11d-88cd-4274-beb4-7a0a0a00ba78.png)

**_-Step 3._**  Drag your gameobjects that you want to be used as the randomly activated gameobject, into the slots in the "SetRandomObjectsActive" component. For this demonstration I have used 3 basic 3D objects (Cube, Sphere, Capsule). 

![image](https://user-images.githubusercontent.com/99989323/161403055-7a040113-5838-4169-b5e9-b645afd7a16b.png)

**_-Step 4._**  You must select each gameobject that you want to randomly activate and uncheck the setactive box in the inspector 

![image](https://user-images.githubusercontent.com/99989323/161405550-02163b55-b625-4c8e-b050-afb6833e617a.png)

Now when the skater enters the trigger, it will randomly setactive one of the 3d shapes. 

___

### Download gear on trigger
___

### Trick Detection

___

### Player Reference




