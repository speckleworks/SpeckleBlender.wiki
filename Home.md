# SpeckleBlender Wiki

## About
Gut-wrenching prose goes here.

## Usage

## Examples

### Transferring texture coordinates and material from Rhino to Blender
This example is useful for quickly getting UV mapped geometry from Rhino to Blender with automatic material assignment.

Texture coordinates can be attached to an outgoing Speckle object by flattening the coordinates into a space-separated string of values, and base64-encoded. Once attached to a `texture_coordinates` tag, they will be parsed by Blender into UV coordinates.

A `material` tag can be specified the same way. 

![Material tags in Rhino / Grasshopper](SpeckleBlender/wiki/img/sb_material_tags_example.PNG)

SpeckleBlender will look for a `material` tag with a `name` sub-tag in the incoming Speckle object. If found, it will look for a corresponding material with the same name in the Blender scene and create one if it doesn't find it. This material will be assigned to the incoming Speckle object.

![Material linking in Blender](SpeckleBlender/wiki/img/sb_render_example.PNG)