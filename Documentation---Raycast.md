## System that allow us to perform raycast against RigidBodies and CollisionComponent. We can then perform custom behaviour for our collisions.
Here the Vector3 are the ReactPhysic's one, not the Dilligent's one.

***
### Constructor
Raycast()

***
### Constructor
Raycast(Vector3 startPoint, Vector3 EndPoint)

***
### Destructor
~Raycast()

***
### Setter
void SetRaycastPosition(Vector3 startPoint, Vector3 EndPoint)

***
### Getter for RaycastInfo Body, pointer to the collision body or rigid body that has been hit by the ray 
CollisionBody* GetRaycastInfoCollisionBody()

***
### Getter for RaycastInfo Collider, pointer to the collider that has been hit by the ray
Collider* GetRaycastInfoCollider()

***
### Getter for RaycastInfo Hit Fraction, fraction distance of the hit point between startPoint and endPoint of the ray. The hit point p is such that p = startPoint + hitFraction ⋅ (endPoint - startPoint)
decimal GetRaycastInfoHitFraction()

***
### Getter for RaycastInfo Mesh Shubpart
int GetRaycastInfoMeshSubpart()

***
### Getter for RaycastInfo triangle index
int GetRaycastInfoTriangleIndex()

***
### Getter for RaycastInfo, surface normal of the collider at the hit point in world-space coordinates 
Vector3 GetRaycastInfoVectorNormal()

***
### Getter for RaycastInfo, return hit point in world-space coordinates 
Vector3 GetRaycastInfoWorldPoint()

***
### This function is for using the raycast against multiple bodies (all the one that he will encounter)
void UseRaycast(PhysicsWorld* world, MyRaycastCallback raycastCallback)

***
### Raycast against a specific collider body or rigidbody, return true if the collision happend
bool UseRaycastBody(CollisionBody* body)

***
### Raycast against a specific collider, return true if the collision happend
bool UseRaycastCollider(Collider* collider)

***
### Start position of the Raycast
Vector3 _startPoint

***   
### End poisition of the Raycast
Vector3 _endPoint

***   
### Raycast in the ReactPhysics engine
Ray     _ray

***
### Struct that will old all the data for a raycast when it will it something
RaycastInfo _raycastInfo