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
### Getter for RaycastInfo Body
CollisionBody* GetRaycastInfoCollisionBody()

***
### Getter for RaycastInfo Collider
Collider* GetRaycastInfoCollider()

***
### Getter for RaycastInfo Hit Fraction
decimal GetRaycastInfoHitFraction()

***
### Getter for RaycastInfo Mesh Shubpart
int GetRaycastInfoMeshSubpart()

***
### Getter for RaycastInfo body
int GetRaycastInfoTriangleIndex()

***
### Getter for RaycastInfo Vector normal
Vector3 GetRaycastInfoVectorNormal()

***
### Getter for RaycastInfo World point of impact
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