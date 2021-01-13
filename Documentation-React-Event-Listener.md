## System that allow us to turn a collision component into an event listener. The component can then be used as a trigger.
This class inherit directly from the EventListener of ReactPhysics3D. In order to be used, we have to override a specific method from EventListener.

***
### This is the function that inherit from EventListener. It will be called as soon as the trigger will be triggered.
The function with return an OverlapCallback element holding a callbackData.

This callback contains the number of overlaping element and each overlap pair.

Each pair contains both rigidbody and collider in conflict, plus they also contains a type that indicate if the collision just started, is ongoing, or is ending.

For more information please refer to the documentation of react physic about [Overlap Pairs](https://www.reactphysics3d.com/documentation/api/html/classreactphysics3d_1_1_overlap_callback_1_1_overlap_pair.html).

    virtual void onTrigger(const OverlapCallback::CallbackData& callbackData) override;


***

## How to use it ?
It's really simple to use. First you have to declare a ReactPhysic element and initialize it. Then you have to declare a ReactEventListener event, no need to initialize it.

After that, add the listener to the react physic engine using setEventListener.

Then you have to create an Actor with a rigidbody and a collision component. I'll take the same example as "How tu use it ?" section of CollisionComponent documentation. 

You tell that this component is a trigger by using setIsTrigger on the collider of the component.
After that, simply call the update of the physic world each frame, and the function will be called when the trigger will be triggered.

//Creation of the physic world and listener

`ReactPhysic* _reactPhysic = new ReactPhysic();`
`ReactEventListener _listener;`
`_reactPhysic->GetPhysicWorld()->setEventListener(&_listener);`

//Creation of the actor with a rigidbody and a collision component
//Create a plane

`Plane* plane = new Plane(Init, m_BackgroundMode, "plane1");`

`plane1->setPosition(float3(0, 0, 0));`

//rb

`reactphysics3d::Transform planeTransform(reactphysics3d::Vector3(0, 0, 0), reactphysics3d::Quaternion::identity());`

`RigidbodyComponent* rigidbodyPlane = new RigidbodyComponent(plane ->GetActor(), planeTransform, _reactPhysic->GetPhysicWorld());`

`rigidbody->GetRigidBody()->setType(BodyType::STATIC);`

`planeTransform->addComponent(rigidbody);`

//collision

`BoxShape* boxShape = _reactPhysic->GetPhysicCommon()->createBoxShape(reactphysics3d::Vector3(2.5, 2.5, 2.5));`

`CollisionComponent* colisionComponent = new CollisionComponent(plane->GetActor(), boxShape);`

`reactphysics3d::Transform baseCollisionTransform(reactphysics3d::Vector3::zero(), reactphysics3d::Quaternion::identity());`

`colisionComponent->SetCollider(rigidbodyPlane->GetRigidBody()->addCollider(boxShape, baseCollisionTransform));`

//set the collision as a trigger

`colisionComponent->GetCollider()->setIsTrigger(true);`

`actor->addComponent(colisionComponent);`