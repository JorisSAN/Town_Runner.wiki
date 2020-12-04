## Component that handles the rigidbody for an Actor with the help of ReactPhysic3D engine
## This class is child class of Component (rajouter lien)

***
### Class constructor, call parent class constructor with ownerP and assign a value to _rigidbody with transform and _world.
    RigidbodyComponent(Actor* ownerP, Transform transform, PhysicsWorld* _world);

***

    RigidbodyComponent(Actor* ownerP, Transform transform, PhysicsWorld* _world, int updateOrder);

***

    RigidbodyComponent() = delete;

***

    virtual ~RigidbodyComponent();

***

    RigidbodyComponent(const RigidbodyComponent&) = delete;

***

    RigidbodyComponent& operator=(const RigidbodyComponent&) = delete;

***


    virtual void update(double CurrTime, double ElapsedTime);

***


    TypeID GetType() const override { return TRigidbodyComponent; }

***


    //Getter / Setters
    void       SetRigidBody(RigidBody* rigidbody) { _rigidBody = rigidbody; }

***

    RigidBody* GetRigidBody() { return _rigidBody; }

***
private:
    RigidBody* _rigidBody;