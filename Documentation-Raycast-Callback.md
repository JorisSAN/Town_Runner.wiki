## This is the class that you assign to a raycast in order to be called as soon as he hit something.
This class is very simple to use. 
It inherits from the [RaycastCallback](https://www.reactphysics3d.com/documentation/api/html/classreactphysics3d_1_1_raycast_callback.html) class of ReactPhysics 3d. 
In order to use it, you have to specialize its only function, notifyRaycastHit, and then assign your MyRaycastCallback object to your raycast (see How to use it in raycast doc for assign it to your raycast).
While specializing this function, you will define the behaviour of the callback.

***

### Callback function
`decimal notifyRaycastHit(const RaycastInfo& info);`

RaycastInfo is self explanatory, see the ReactPhysics [documentation](https://www.reactphysics3d.com/documentation/api/html/structreactphysics3d_1_1_raycast_info.html) about it for more info.

You should use the return value to control the continuation of the ray. The returned value is the next maxFraction value to use. If you return a fraction of 0.0, it means that the raycast should terminate. If you return a fraction of 1.0, it indicates that the ray is not clipped and the ray cast should continue as if no hit occurred. If you return the fraction in the parameter (hitFraction value in the RaycastInfo object), the current ray will be clipped to this fraction in the next queries. If you return -1.0, it will ignore this collider and continue the ray cast. 


***
If you want to have severals behaviours for your raycast, you can create as many MyRaycastCallback's style class as you want, just remeber to make it inherits from RaycastCallback and to specialize the function.