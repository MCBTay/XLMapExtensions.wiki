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

This is a useful tool to stop the player going into area they shouldn't. An example being if the player is going out of the bounds of the map, they can be returned to their session marker.

**How To Use**

**_-Step 1._**   Create a 3D object to use as a trigger and place in the area you don't want the player to go, scale the object as required. Name this gameobject "Respawn Trigger". In the inspector turn off the mesh renderer and check "Is Trigger" on the collider component.

![image](https://user-images.githubusercontent.com/99989323/160504578-060d2c08-a80e-413e-baf9-58ebb9f8eb53.png)

**_-Step 2._** Add the "Respawn On Trigger" component to the "Respawn Trigger" object.

![image](https://user-images.githubusercontent.com/99989323/160504887-4305eabd-b703-4f81-b6c3-19f6a42533f0.png)

The skater will now return to their session marker when they enter the trigger.

___

   
