![Events](https://user-images.githubusercontent.com/33253710/177016392-c255c3b8-4c37-4d79-babc-d158004894ac.jpg)

<p align=center>The events system is a simple extension to system actions that makes sure no method is over-subscribed to.</p>

# Namespace
<code>Scarlet.ModularComponents</code>

<br>

# Usage
## Event Creation
To get started with the events system you'll need to first create an event. This can either be in the <code>Events.cs</code> class provided in this library or in any static class of your own. It's recommended to use a static class for ease of access to the events. To define an event, write something like the examples below:

![evt1](https://user-images.githubusercontent.com/33253710/156997440-e86737ad-98ed-43fd-a512-c72343a90104.png)

Making the events readonly just helps us not edit it accidentally and defining it as a new event is just cleaner as it won't need to be initialized anywhere else before use. 

For events with parameters there are 8 extra classes in the <code>Evt.cs</code> file that allow for it. If you need more parameters, you can make additional ones as they all follow the same setup, just with an extra generic field to use in the class. To define a parameter event, use something like the following:

![evt2](https://user-images.githubusercontent.com/33253710/156997458-682286c1-4d1d-428d-afc7-d5caf055a046.png)
  
## Event Subscribing
  Subscribing to events is as easy as it is to do with actions. Instead of using <code>+=</code> or <code>-=</code> to subscribe, the events system has 2 simple methods, being <code>Add()</code> & <code>Remove()</code>. Note that any method subscribing to an event will need to have the same number of parameters of the same type to subscribe correctly. Some examples using the same events defined in the creation section above: 

![Events Example](https://user-images.githubusercontent.com/33253710/167203644-ef7e803f-1b5d-461c-bc35-19b10cbec3ad.png) ![Events Example 2](https://user-images.githubusercontent.com/33253710/167203641-bd7e6041-e23a-4982-a5d3-38326173b4d4.png)

## Event Raising
Raising events is essentially invoking the action. It is done by just calling the <code>Raise()</code> method on the event you want to call. Using the examples from above again to showcase this:

![Events Example 3](https://user-images.githubusercontent.com/33253710/167203658-4b3b7e2c-00ee-4214-8f51-4ba90b479545.png)

## Delayed Events
You can use delayed events from the <code>DelayedEvt.cs</code> class. It works exactly the same as the standard <code>Evt.cs</code> class with the exception of the raise method having an extra option parameter for the delay. The delay is defined in milliseconds, so 1000 = 1 second & 500 = 0.5 etc.

![DelayedEvtExample](https://user-images.githubusercontent.com/33253710/168154518-630a1e30-cdcd-48a5-ad4e-46463d46c737.png)