# Why

Often times we press buttons when we want events to occur. For instance, when we type on a keyboard, every time I hit a key, I want a letter to type. If I sometimes hit keys, and a letter doesn't type, or it types a letter twice; a keyboard would be very frustrating to use. Now your keyboard does type letters more than once if you "hold down a keyyyyyyyyyy" but it does it in a predictable way. 

Switches are not as simple as they first might appear and we are going to talk about 3 topics related to switches. 
1. Switch bounce and debouncing
1. Oneshots and edge detection
1. Interrupts and polling

## Characteristics of Switches

Switches are mechanical devices that bring two conductors together to close a circuit. Typically switches that we work with are pieces of metal with an air gap between them. 

Like this one!
![Internals of a basic limit switch](https://cdn.shopify.com/s/files/1/0615/2193/files/limit_switch_medium.png?v=1485197829)

When a switch is open there is usually a voltage difference between the pins. Closing the switch causes current to flow through the pins at low resistance, which causes the voltage to become the same. How that is read by a computer is another topic for another article. 

Bounce is caused by two factors. Switch Arcing and mechanical "bounce".

Right before the metal on the switches touches, there are little sparks that jump across the very small air gap of the closing switch. These sparks (and the resulting current, cause fluctuations in the voltage of the pin until full contact is established. This electrical arcing is more pronounced as the voltage across the switch is increased. 

Also, when the switch contacts close, the switch has a bit of momentum. When the switch slams into the stationary pin the switch will vibrate against the pin like a diving board. This behavior will make and break contact several times. 

These two behaviors happen at millisecond or microsecond speeds; but these are well within the speeds that things happen in electronics. 

this is what "switch bounce" looks like  mechanically:

![](https://www.picotech.com/images/uploads/experiments/_sml/switch_bounce.gif)

## Edges
When we press switches, often times we care about the the transition from one state to the next state. Consider starting your car. On older cars, when you start the car, you turn a key and hold it until the engine starts. Then you have to know to let it go, and maybe pump the gas pedal a bit (depending on how old your car is. In modern cars, you can press (or press and hold) a button and the whole sequence of turning on the power, engaging the starter motor, adding fuel, disengaging the starter motor, etc. happens automatically. 

If a switch press is to represent an event instead of a state, we need to detect those edges or "transitions"

## Polling and interrupts
Suppose you were really excited about something you ordered online; but you needed to be home to sign for the package. You knew it was going to arrive today, so you wait around at home; at the end of the day you realize there is a note on your door that they tried to deliver it but you weren't there; argh!

So the next day, every 10 minutes you look out the window to check for the delivery truck. You check over any over again and then one time you go to check and theres another note... argh!

So the last day you put a big sign outside that says "RING THE DOORBELL" and low and behold they ring the doorbell while you are on the toilet. You finish up, and come to the door, and you just see them driving off. Argh!

Microcontrollers have the same struggles. Sometimes they are checking the status of their pins, but sometimes they are doing other things. As long as they check their pins more quickly than events happen they can detect an event. This is called "polling". 

What if instead you don't want to constantly check your pins, you only want to check the pin when the "doorbell rings". Well micro-controllers have special hardware called "interrupts" that will cause the processor to stop what it's doing and go check the pin. They do that immediately, and deal with whatever they are supposed to do. They do this "interrupt service routine" immediately because it's time sensitive. 

