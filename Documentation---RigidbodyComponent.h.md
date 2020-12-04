## Component that handles the rigidbody for an Actor with the help of ReactPhysic3D engine
## This class is child class of Component (rajouter lien)

***
### Class constructor. Call parent class constructor with ownerP and assign a value to _rigidbody with transform and _world. With this constructor, the default update order is assigned.
    RigidbodyComponent(Actor* ownerP, Transform transform, PhysicsWorld* _world);

***
### Class constructor. Call parent class constructor with ownerP and updateOrder. Assign a value to _rigidbody with transform and _world.
    RigidbodyComponent(Actor* ownerP, Transform transform, PhysicsWorld* _world, int updateOrder);

***
### Delete this functionality.
    RigidbodyComponent() = delete;

***
### Class destructor.
    virtual ~RigidbodyComponent();

***
### Delete this functionality.
    RigidbodyComponent(const RigidbodyComponent&) = delete;

***
### Delete this functionality.
    RigidbodyComponent& operator=(const RigidbodyComponent&) = delete;

***
### Class update function. Take the position of _rigidbody in the physics engine, and assign it to the actor.
    virtual void update(double CurrTime, double ElapsedTime);

***
### Return the type of this component.
    TypeID GetType() const override { return TRigidbodyComponent; }

***
### Setter for the rigidBody.
    void SetRigidBody(RigidBody* rigidbody) { _rigidBody = rigidbody; }

***
### Getter for the rigidBody.
    RigidBody* GetRigidBody() { return _rigidBody; }

***
### Value the rigidbody in the physics engine. The type RigidBody is a type of ReactPhysic.
    RigidBody* _rigidBody;