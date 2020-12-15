## Component that handles the rigidbody for an Actor with the help of ReactPhysic3D engine. This class is child class of Component (rajouter lien)

***
### Class constructor. Call parent class constructor with ownerP and assign a value to _rigidbody with transform and _world. With this constructor, the default update order is assigned.
    RigidbodyComponent(Actor* ownerP, Transform transform, PhysicsWorld* _world)

***
### Class constructor. Call parent class constructor with ownerP and updateOrder. Assign a value to _rigidbody with transform and _world.
    RigidbodyComponent(Actor* ownerP, Transform transform, PhysicsWorld* _world, int updateOrder)

***
### Delete this functionality.
    RigidbodyComponent() = delete

***
### Class destructor.
    virtual ~RigidbodyComponent()

***
### Delete this functionality.
    RigidbodyComponent(const RigidbodyComponent&) = delete

***
### Delete this functionality.
    RigidbodyComponent& operator=(const RigidbodyComponent&) = delete

***
### Class update function. Take the position of _rigidbody in the physics engine, and assign it to the actor.
    virtual void update(double CurrTime, double ElapsedTime)

***
### Return the type of this component.
    TypeID GetType() const override

***
### Setter for the rigidBody.
    void SetRigidBody(RigidBody* rigidbody)

***
### Getter for the rigidBody.
    RigidBody* GetRigidBody()

***
### Value the rigidbody in the physics engine. The type RigidBody is a type of ReactPhysic.
    RigidBody* _rigidBody

### How to use it ? 
In order to use the Rigidbody, you have to initialize one with the constructor first.
Create an actor (here a plane). Then, create it's transform with the ReactPhysic type.
Call the RigidBody constructor with all those information.

Don't forget to add the RigidBody the actor's components !

A RigidBody can have three types :  BodyType::STATIC,  BodyType::KINEMATIC,  BodyType::DYNAMIC.
A RigidBody static has infinite mass, zero velocity but its position can be changed manually. Moreover, a static body does not collide with other static or kinematic bodies.

On the other side, a kinematic body has infinite mass, its velocity can be changed manually and its position is computed by the physics engine. A kinematic body does not collide with other static or kinematic bodies.

Finally, A dynamic body has non-zero mass, non-zero velocity determined by forces and its position is determined by the physics engine. Moreover, a dynamic body can collide with other dynamic, static or kinematic bodies.

When you create a new body in the world, it is of dynamic type by default. You can change the type of the body using the RigidBody::setType() method.

Your RigidBody will be updated via the ReactPhysic update, all you have to do is to make sure to call _reactPhysic->Update() at each frame.

    `//Create a plane`
    `Plane*                    plane = new Plane(Init, m_BackgroundMode, "plane1");`
    `plane1->setPosition(float3(0, 0, 0));`
    

    `//rb`
    `reactphysics3d::Transform planeTransform(reactphysics3d::Vector3(0, -1, 0), reactphysics3d::Quaternion::identity());`
    `RigidbodyComponent* rigidbodyPlane = new RigidbodyComponent(plane ->GetActor(), planeTransform, _reactPhysic->GetPhysicWorld());
    rigidbody->GetRigidBody()->setType(BodyType::STATIC);
    planeTransform->addComponent(rigidbody);`


Then you have to upload it at each frame, so the Physic World can be update with the rendering one.

`_reactPhysic->Update();`


If you want to add something specific to the physic world (like a rigidbody), please go refer to the "How to use it ?" section of the corresponding object.
