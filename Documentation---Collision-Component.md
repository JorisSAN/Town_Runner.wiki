## Component that handles the rigidbody for an Actor with the help of ReactPhysic3D engine. This class is child class of Component (rajouter lien). This class requires a RigidBody Component to work

***
### Class constructor. Call parent class constructor with ownerP. Add the collisionShape to _collisionsShape vector and set _collider to nullptr.
    CollisionComponent(Actor* ownerP, CollisionShape* collisionShape)

***
### Class constructor. Call parent class constructor with ownerP and updateOrder. Add the collisionShape to _collisionsShape vector and set _collider to nullptr.
    CollisionComponent(Actor* ownerP, CollisionShape* collisionShape, int updateOrder)

***
## Class constructor. Call parent class constructor with ownerP. Add assign collisionShape to _collisionsShape vector.
    CollisionComponent(Actor* ownerP, std::vector<CollisionShape*> collisionShape)

***
### Class constructor. Call parent class constructor with ownerP and updateOrder. Add assign collisionShape to _collisionsShape vector.
    CollisionComponent(Actor* ownerP, std::vector<CollisionShape*> collisionShape, int updateOrder)
   
***
### Delete this functionality.
    CollisionComponent() = delete

***
### Class destructor.
    virtual ~CollisionComponent()

***
### Delete this functionality.
    CollisionComponent(const CollisionComponent&) = delete

***
### Delete this functionality.
    CollisionComponent& operator=(const CollisionComponent&) = delete

***
### Class update function. Does nothing for the moment.
    virtual void update(double CurrTime, double ElapsedTime)

***
### Return the type of this component.
    TypeID GetType() const override

***
### Setter for the _collisionsShape.
    void SetCollisionShape(std::vector<CollisionShape*> collisionShape)

***
### Getter for the _collisionsShape.
    std::vector<CollisionShape*> GetCollisionShape()

***
### Add a collisionShape to _collisionsShape.
    void AddCollisionShape(CollisionShape* collisionShape)

***
### Remove a collisionShape from  _collisionsShape.
    void RemoveCollisionShape(CollisionShape* collisionShape)

***
### Setter for _collider.
    void SetCollider(Collider* collider)

***
### Getter for _collider.
    Collider* GetCollider()

***
### A vector of all the collision shape of the Actor (at least one). CollisionShape is a class of ReactPhysic3D.
    std::vector<CollisionShape*> _collisionShape

***
### The collider of the rigidbody. Collider is a class of ReactPhysic3D.
    Collider* _collider

***
### How to use it ?

In order to use a collision component, you first need a rigidbody. I'll take the exact same example of the "How to use it ? " section from the Rigidbody Component. I will not details the first part then,only the one that interest us.
Then you can attach as many as collision component as you want.

To create a collision you first have to choose a collision shape. I won't details all the collision shape here, only the one that I use as an example. To see all collision shape of ReactPhysic, please go refer to the part 11.1 of the [ReactPhysics documentation](https://www.reactphysics3d.com/usermanual.html) .



`//Create a plane`

`Plane* plane = new Plane(Init, m_BackgroundMode, "plane1");`
`plane1->setPosition(float3(0, 0, 0));`


`//rb`

`reactphysics3d::Transform planeTransform(reactphysics3d::Vector3(0, -1, 0), reactphysics3d::Quaternion::identity());`
`RigidbodyComponent* rigidbodyPlane = new RigidbodyComponent(plane ->GetActor(), planeTransform, _reactPhysic->GetPhysicWorld());`
`rigidbody->GetRigidBody()->setType(BodyType::STATIC);`
`planeTransform->addComponent(rigidbody);`


`//collision`

`BoxShape* boxShape = _reactPhysic->GetPhysicCommon()->createBoxShape(reactphysics3d::Vector3(2.5, 2.5, 2.5));`
`CollisionComponent* colisionComponent = new CollisionComponent(plane->GetActor(), boxShape);`
`colisionComponent->SetCollider(rigidbodyPlane->GetRigidBody()->addCollider(boxShape, planeTransform));`
`actor->addComponent(colisionComponent);`
