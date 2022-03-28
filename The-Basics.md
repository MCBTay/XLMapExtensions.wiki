### What are the XL Map Extensions? 

XLME is a series of script components that you apply to game objects, to make things happen in your map. 

![Screenshot_27](https://user-images.githubusercontent.com/99989323/160239701-ea7cbb4e-e4a9-48f1-8224-acf2b0ac179e.png)

But to understand how to use these components, you will need to learn the basics of triggering them, with Unity's trigger system.
___

### What are triggers?

A trigger is a gameobject with a collider that works like a switch, by either turning something on or off. Instead of the collider stopping the skater (like a collider on a wall would usually do), the trigger collider only triggers an event. 

A trigger collider should be used on primitive collider (Cube, Sphere, Capsule). You can make a mesh collider a trigger by making the collider "Convex". But in the act of making a mesh collider convex, it will alter the shape of your mesh collider, which usually makes the collider not fit the mesh very well. 

To demonstrate this issue with mesh colliders I have added a mesh collider to one of Easy Day's benches so you can see the difference between Non-Convex and Convex Colliders
 
**NON-CONVEX MESH COLLIDER**

![Screenshot_28](https://user-images.githubusercontent.com/99989323/160243844-1a3a6f09-bc20-43a2-bc74-5d602f087d4e.png)

**CONVEX MESH COLLIDER**

![Screenshot_30](https://user-images.githubusercontent.com/99989323/160244064-1dcc059f-e8bb-4e1a-8330-8cc8e9ab2fea.png)
___

### How To Make A trigger

**_-STEP 1._**  Place a 3D GameObject in your scene and name it "Trigger". This is what will be used as a trigger. 

**_-STEP 2._**  Scale the Trigger to the correct size. Turn off the mesh renderer (as not to have a random object visible in your map) and check the "Is Trigger" box.

![Screenshot_31](https://user-images.githubusercontent.com/99989323/160246766-b1cf5fce-b3ca-4205-baf0-7971a126addf.png)
___

### Creating an event with XLME and a trigger

In this example we will make an event to teleport the Skater from the trigger collider to a new location.

**_-STEP 1._**  On the trigger in the above example I will add the "Teleport Player On Trigger" component. This can be done in 2 ways, either way works, the choice is yours. The first way is to have the Trigger selected in the hierarchy and dragging the Teleport Player On Trigger component from your assets into the inspector panel. The second way is, whilst the trigger is selected in the hierarchy go to the inspector panel and click on "Add Component". You can then type in the search bar for the teleport component and add it to the trigger.

![Screenshot_32](https://user-images.githubusercontent.com/99989323/160256518-41cad3d3-82b5-4036-bfe5-294bfc7cfc28.png)

**_-STEP 2._**  Rename your trigger to make it easily identifiable, I am naming it "Teleport Trigger". In your hierarchy create a new empty game object and name it "Teleport Spawn Location". Position this gameobject where you would like the skater to teleport to. I have postioned it on top of this building.

![Screenshot_33](https://user-images.githubusercontent.com/99989323/160261666-eb164a47-9086-4dc7-b231-360402ae62e6.png)

**_-STEP 3._**  Select your "Teleport Trigger" in your hierarchy. In the inspector you will see an option to place a gameobject into the "Teleport Player On Trigger" component, into the "Location To Teleport" slot. 

![image](https://user-images.githubusercontent.com/99989323/160261842-8697c5e8-ef69-485a-98e3-6588798d988b.png)

 Now drag the "Teleport Spawn Location" gameobject from the hierarchy into the "Location To Teleport" slot in the inspector.

 ![Screenshot_34](https://user-images.githubusercontent.com/99989323/160261942-30b3669d-d132-4e43-8bd2-3c3dbcbea31c.png)

Now when you play this map in game the skater will teleport to the building roof when he skates into the trigger. 

___

Continue on to [The Components](https://github.com/MCBTay/XLMapExtensions/wiki/The-Components)
