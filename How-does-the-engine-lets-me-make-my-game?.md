Short Answer: The engine is like a C++ library. You'll be able to acess it's functions and classes to make your game easily.

Long Answer:

## Objects and Object Types

_Object Types_ are the classes, and _Objects_ are their instances.
That's how they are going to be referenced from now on. 
So when you see "_Object Type_" we're talking about all the objects
of the same TYPE. When you see "_Object_", we are talking about an instance 
of said type.

## Layout and Hierarchy

There's not much hierarchy on Toyvox, apart from the organization of the world.
Your World may have many layouts, that are instances of `Layout3D`.
_Layouts_ have Objects that are sorted by layer and _WOrder_.
Their position on the layout doesn't matter, just their **UNIQUE IDs** (UIDs),
that are assigned when they're created.

There is the possibility to create Object Types. They're an _extension_ of the default
`Object3D` Class, but they can have unique _instance variables_.
_Instance variables_ are shared by Object Types, but they hold an unique value for
each instance of the type. That's useful for creating Health, Ammo, etc.

Objects can be removed from one Layout and added to another, keeping it's properties,
but this time, relative to the other layout.
For example, if you remove a monster with position (4, 3, 5) it will enter the other
layout with the same position. So make sure to explicitly change it if you want.

### Parenting

Objects can also be placed into object groups, that can be moved by themselves.
Their position now it relative to the group.

## Eventing System

Toyvox will have a structure of events that have actions that are called when their
conditions are true. For each reachable event, it tests: if its condition is true,
and if that condition is in trigger mode, if it was true last tick.

For example:

`A Is overlapping B -> print("Overlapping")`

will spam `Overlapping` on the exit, when object type A is overlapping object type B.
By changing that event to Trigger mode, you get something like.

`When A collides with B -> print("Overlapping")`

This event will only trigger it's actions when it's condition is true,
but will only run once.

The eventing aspect guarantees that the System will be able to manipulate the objects.
They objects, don't contain any piece of logic, just their unique properties.
They're more like toys, puppets that the system can play with.

Also, there will be default functions to test conditions that doesn't need the custom instance variables, or checks a condition with the system itself (like `onUpdate()` or `onLayoutStarted()`), so you won't have to make all of them for yourself. Those conditions, that may be needed for the majority of the games made with the engine, will be present on the default conditions library. So you'll be able to check them without much difficulty.

To setup an event, you can create functions and set the event's condition and actions to pointers to them
(You will probably make a header file just to group your conditions and actions -- an eventing sheet!)

The event's condition is a pointer to a function that returns a `bool`. Also, you can add multiple conditions to an event, in a certain order. The actions will only be executed if all the conditions return `true`.

Also, the event can be in Trigger Once mode. In that mode, even if the condition remains true, the actions will be executed only once! That's what differs KeyPress, and KeyDown, for example:

```
Key B is down -> //repeats this code every tick until B isn't down anymore.

[TriggerOnce] Key A is down -> //executes this code once, and will only execute again when you release and press A again.
```

This system is very powerful because you can make a trigger to detect anything that happens with your objects. And then you can add your own code, to handle it.

***

> ### Before continuing, let's refresh some of our terminology of variables!
> * With *Global Variables* we'll be referring to variables declared outside any of the functions. They are acessible from any of them.
> * With *Local Variables* we'll be referring to variables declared inside an event, thus, inacessible from outside. It's value can be saved onto a Global Variable, however.
> * *Instance Variables* are defined by an Eventing Group or Object Type. Every member of one of those inherits the variable slots, but have their own values to it.
> * *Property* are the variables that are default between the object, and not set by the user. For example, the Object's position, size, or the Layout current camera.

### Eventing Groups

Toyvox will allow to create Eventing Groups, so you can stack objects that are similar.
Any events that references an Eventing Group, references all of it's children object types.
Eventing Groups, similar to Object Types, can have instance variables.

The difference between an Object Type and an Eventing Group is that that's the only thing they can do,
group Object Types together.

An Eventing Group that has two Object Types included, behaves like a superclass of those. You can't, however, add
Eventing Groups to Eventing Groups, so there's no actual said hierarchy structure.