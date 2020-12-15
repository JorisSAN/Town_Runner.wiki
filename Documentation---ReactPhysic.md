## Class that Handle the ReactPhysic3D engine. Enverything related to physics will be here.

***
### Class constructor. Create the world settings and initialize _world with those settings.
    `ReactPhysic()`
***
### Class destructor.
    `~ReactPhysic()`
***
### Class update funciton. Update the physics world (ReactPhysic function). 
    `void Update()`
***
### Getter for _physicCommon.
`PhysicsCommon* GetPhysicCommon()`
***   
### Getter for _world.
 `PhysicsWorld* GetPhysicWorld()`
***   
### Getter for _timeStep.
 `const decimal GetTimeStep()`
***
### This class contains the basic physics settings that will be used for setting the worlds. Physic common is a type of ReactPhysic.
    `PhysicsCommon _physicsCommon`
***   
### This is a reference to the world created with _physicsCommon. All the actor that will have physics will be in this world. Physic common is a type of ReactPhysic.
    `PhysicsWorld* _world`
***
### Frequence of the update. Decimalcommon is a type of ReactPhysic.
    `const decimal _timeStep = 1.0f / 60.0f`
****
### How to use it ? 
In order to use the React Physic engine, you have to initialize it and keep track of it.

`ReactPhysic* _reactPhysic = new ReactPhysic();`


Then you have to upload it at each frame, so the Physic World can be update with the rendering one.

`_reactPhysic->Update();`


If you want to add something specific to the physic world (like a rigidbody), please go refer to the "How to use it ?" section of the corresponding object.

