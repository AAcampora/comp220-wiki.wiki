### Parallax Displacement Mapping

## Introduction: 

Parallax Mapping (also known as offset mapping, Height mapping, is an evolution of the previous techniques of bump mapping and normal mapping.

The parallax mapping exploits the Parallax effect. 

The Parallax effect is a phenomenon caused by the displacement and difference of the apparent position of an object viewed in two different lines of sight.[2] 
To notice how the parallax effect Works, you can focus on an object, cover one of your eyes, and then slowly shift your hand from an eye to cover the other. You will notice that the object that you were following will that has moved slightly. The use of 2 fields of you allows any living being to triangulate the position of an object in view, archiving depth perception.

What Parallax mapping does is "_to displace at a point on the rendered polygon by a function of the view angle in tangent space (the angle relative to the surface normal) and the value of the height map at that point_".[1]

More the steeper is the angle created by the observer, more the coordinates of the texture are displaced, giving the illusion of depth that changes as the view shifts.

## Programming Application 

In order to be able to recreate this effect, you should be including to your project:
* a Diffuse Texture, which is the map that consolidates the texture of a map. [3]
* a Normal Map, which adds the points where the textures have indentation and bumps. [4]
* a Displacement Map, which will decide which part of the texture will rise up [5]

The illusion breaks if the lighting doesn't match the surface projected, and in order to avoid this, we use a combination of Height Maps and normal maps in order to maintain the light in position [6].


## References

* 1 ^ Wikipedia.Org, "_Parallax mapping_". [online resource] https://en.wikipedia.org/wiki/Parallax_mapping.
* 2 ^ Wikipedia.Org, "_Parallax_",[Online Resource] https://en.wikipedia.org/wiki/Parallax
* 3 ^ CryEngine.com, "_Diffuse maps_" by Andrew Stifter (2014). [Online Resource], https://docs.cryengine.com/display/SDKDOC2/Diffuse+Maps
* 4 ^ TeamTreeHouse, "_Understeanding Normal Maps_" by Nick Pettit (2015. [Online Resource], https://blog.teamtreehouse.com/understanding-normal-maps.
* 5 ^ Wikipedia.Org, "_Displacement Mapping_". [Online resource], https://en.wikipedia.org/wiki/Displacement_mapping
* 6 ^ LearnOpenGL.Com, "_Parallax Mapping_"]. [Online Resource], https://learnopengl.com/Advanced-Lighting/Parallax-Mapping