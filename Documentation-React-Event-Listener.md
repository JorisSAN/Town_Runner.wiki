## System that allow us to turn a collision component into an event listener. The component can then be used as a trigger.
This class inherit directly from the EventListener of ReactPhysics3D. In order to be used, we have to override a specific method from EventListener.
In order to create different behaviour for triggers, we will need to create different child class of EventListener.

***
### This is the function that inherit from EventListener. It will be called as soon as the trigger will be triggered.

    `virtual void onTrigger(const OverlapCallback::CallbackData& callbackData) override;`

