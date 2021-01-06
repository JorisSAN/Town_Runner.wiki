## System that allow us to perform raycast against RigidBodies and CollisionComponent. We can then perform custom behaviour for our collisions.
Here the Vector3 are the ReactPhysic's one, not the Dilligent's one.

***
### Constructor
`Raycast()`

***
### Constructor
`Raycast(Vector3 startPoint, Vector3 EndPoint)`

***
### Destructor
`~Raycast()`

***
### Setter
`void SetRaycastPosition(Vector3 startPoint, Vector3 EndPoint)`

***
## Getter for a Ray
`Ray GetRay()`

***
### Getter for RaycastInfo Body, pointer to the collision body or rigid body that has been hit by the ray 
`CollisionBody* GetRaycastInfoCollisionBody()`

***
### Getter for RaycastInfo Collider, pointer to the collider that has been hit by the ray
`Collider* GetRaycastInfoCollider()`

***
### Getter for RaycastInfo Hit Fraction, fraction distance of the hit point between startPoint and endPoint of the ray. The hit point p is such that p = startPoint + hitFraction ⋅ (endPoint - startPoint)
`decimal GetRaycastInfoHitFraction()`

***
### Getter for RaycastInfo Mesh Shubpart
`int GetRaycastInfoMeshSubpart()`

***
### Getter for RaycastInfo triangle index
`int GetRaycastInfoTriangleIndex()`

***
### Getter for RaycastInfo, surface normal of the collider at the hit point in world-space coordinates 
`Vector3 GetRaycastInfoVectorNormal()`

***
### Getter for RaycastInfo, return hit point in world-space coordinates 
`Vector3 GetRaycastInfoWorldPoint()`

***
### This function is for using the raycast against multiple bodies (all the one that he will encounter)
`void UseRaycast(PhysicsWorld* world, MyRaycastCallback raycastCallback)`

***
### Raycast against a specific collider body or rigidbody, return true if the collision happend
`bool UseRaycastBody(CollisionBody* body)`

***
### Raycast against a specific collider, return true if the collision happend
`bool UseRaycastCollider(Collider* collider)`

***
### Start position of the Raycast
`Vector3 _startPoint`

***   
### End poisition of the Raycast
`Vector3 _endPoint`

***   
### Raycast in the ReactPhysics engine
`Ray     _ray`

***
### Struct that will old all the data for a raycast when it will it something
`RaycastInfo _raycastInfo`

***
## How to use it ?

It's really simple to use, first create a start and end point, then create a RayCast with it. Create an element of type MyRaycastCallback, that will handle the callback after a collision. Then perform the Raycast by calling raycast function of ReactPhysic with the Ray of the Raycast and the callback class.

`// Create the ray`

`reactphysics3d::Vector3 startPoint(0, 5, 0);`

`reactphysics3d::Vector3 endPoint(0, -5, 0);`

`Raycast ray(startPoint, endPoint);`


`// Create an instance of your callback class`

`MyRaycastCallback callbackObject;`

`// Raycast test`

`_reactPhysic->GetPhysicWorld()->raycast(ray.GetRay(), &callbackObject);`