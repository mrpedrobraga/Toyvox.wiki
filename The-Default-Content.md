So, Toyvox, as an engine, takes care of rendering the objects on the screen, and receiving input.
But it would be way harder to develop in Toyvox if you still had to create a lot of functions for all your systems.

That's why we are selecting conditions are probably going to be used, for any game, or a lot, and adding them to a _default library_.

For example, key input is one of the most important things, for every game. So, when adding an event you can add a condition that talks directly to the Input Model, instead of having to implement a listener yourself. Other examples of default functions can be:

* Compare distance from point *PointA* to point *PointB*
* *Object1* is overlapping *Object2*
* *Object1* is inside area (*PointA* to *PointB*)
* *Object1* is Visible from *Camera1*

Also, adding to the default functions, we decided to add some extensions -- but that are actually included in the source folders, and it's up to you to use them or not. But yeah, all of the extensions are so damn useful.

> Note that those extensions are actually very useful but they may take some time to make.

* **The Scene Editor** is actually a runnable program that lets you position objects and add events while seeing them. It uses the engine to render the models.

* **The Model Editor** is also a runnable program, but for making voxel animations and export in the format Toyvox accepts. It's visual as well and lets you configurate animations and add image points. It will then export by generating a file that contains the voxels and an array with the image points.

* **The Physics Engine** will calculate physics based on the models' polygonal collision mesh. So, you can use it to create your game. Even if it is a platformer game with simple physics, you can just, for example, turn off rotation for your character. Then it can still collide realistically with stuff!

* **The Lighting Engine** includes Global Illumination that can create shading over your flat-colourd voxel model. The voxels still can hold only one color, but now they're modified by the lamp. Voxels will be able to cast shadow on other voxels and there will be colored lights as well! Just make sure you don't make shading by yourself this time, just add flat colors to the model :)

> Technically, your code using the engine is an extension as well, so you can make extensions by yourself! Like adding an horror library that have a `jumpscare()` command, for example.