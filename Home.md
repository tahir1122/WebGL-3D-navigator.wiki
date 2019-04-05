# A.  Model Construction:

You will model the 2nd and 3rd floors of of Woodward Hall (CS and SIS
department sections only). Consider the following in designing your model:

1. Since the most of the building is composed of offices(most of whom are
identical in size)  and a few labs, you can model this manually,
using approximate dimensions based on the provided floor plans.

2. Use hierarchical modeling as a way to model the rectangular regions
(offices, labs, etc). Starting with a few basic shapes, you can instance the
primitive shapes to scale and translate to their final position.

3. Ensure there is enough lighting throughout the building. Use a simple lighting model to start with (for instance, just diffuse).

# B.  Navigation, Rendering

n this part, you will add navigation capabilities and texture mapping to make your model more realistic. Your lighting will use the full local lighting model.

1. Add textures to the walls and floors of the modelon each floor. Take pictures  of a sample of the  wall (or some interesting pattern)  to create your texture,and use that to texture map all the polygons that make up the wall; similarly for the floors.  Pictures of wall decorations (faculty images in front of their respective offices, etc) are also possible.

2. Navigation.  You will support a 2.5D style navigation, i.e. you
are always moving in a 2D plane. You can simplify the navigation to move   along the center of the corridors, allowing turning (left or right). If a staircase  or elevator isreached, then the user has a choice to either go up or down (use keyboardshortcuts to make this choice). If an elevator or staircase  is encountered, the user isinstantly transported to the floor above or below and placed in a position tocontinue the navigation