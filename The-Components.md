Here is where we explain what each component does and how to use it. With this knowledge it should give a solid basis to put together some really interesting features in your maps. With a lot of patience and a ton off work its possible to go from making a map, to a full career mode.
___

### Random Spawnpoint Component

This component allows the map creator to place multiple SpawnPoints in their map. When the map is loaded the player randomly spawns to one of these SpawnPoints. 

Imagine if this was used on a large map Such as Easy Day High, or DTLA. Spawning in at a random location rather than the 2 ledges at EDHS or the rail at DTLA, could add more variety and help keep spawning into these maps fresh.

**How To Use**

**_-Step 1._**  Create an Empty GameObject in your hierarchy and name it "Random SpawnPoints", then add the "Random SpawnPoints" component to it in the inspector. 

![image](https://user-images.githubusercontent.com/99989323/160445157-a0cedf2f-07b7-49da-a1b6-6e0a2a090be7.png)

**_-Step 2._**  Create a SpawnPoint with the "SpawnPoint Tag". Duplicate the SpawnPoint object to the required amount you would like (I have made 4 SpawnPoints) and place in locations around your map, where you would like the player to spawn. Make these Spawnpoints children of the "Random SpawnPoints" Gameobject.

![image](https://user-images.githubusercontent.com/99989323/160451120-72cea7cf-7817-4420-acf1-58a844bfbd0b.png)


