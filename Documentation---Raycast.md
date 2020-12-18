## System that allow us to perform raycast against RigidBodies and CollisionComponent. We can then perform custom behaviour for our collisions.

***
Raycast();

***
Raycast(Vector3 startPoint, Vector3 EndPoint);

***
~Raycast();

***
void SetRaycastPosition(Vector3 startPoint, Vector3 EndPoint);

***
CollisionBody* GetRaycastInfoCollisionBody() { return _raycastInfo.body; }

***
Collider* GetRaycastInfoCollider() { return _raycastInfo.collider; }

***
decimal GetRaycastInfoHitFraction() { return _raycastInfo.hitFraction; }
***
int GetRaycastInfoMeshSubpart() { return _raycastInfo.meshSubpart; }

***
int GetRaycastInfoTriangleIndex() { return _raycastInfo.triangleIndex; }

***
Vector3 GetRaycastInfoVectorNormal() { return _raycastInfo.worldNormal; }

***
Vector3 GetRaycastInfoWorldPoint() { return _raycastInfo.worldPoint; }

***
void UseRaycast(PhysicsWorld* world, MyRaycastCallback raycastCallback);

***
bool UseRaycastBody(CollisionBody* body);

***
bool UseRaycastCollider(Collider* collider);

***
Vector3 _startPoint;

***   
Vector3 _endPoint;

***   
Ray     _ray;

***
RaycastInfo _raycastInfo;