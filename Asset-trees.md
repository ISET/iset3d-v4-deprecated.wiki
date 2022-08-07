
The set of objects (shapes) and the transformations applied to those objects are stored in a tree.  The [@tree methods](https://github.com/ISET/iset3d/tree/master/external/matlab-tree) are part of the ISET3d distribution.

The tree representing a scene has four types of nodes (see piAssetCreate).  The two most important are

* **object** - Represents the data in a shape, such as a car
* **branch** - Represents the transforms that will be applied to everything below this node
* **instance** - Represents a copy of an object shape, but with different position, scale, ...

We also include two special types of nodes

* **light** -  Yes, it represents information about a light source
* **marker** - A world coordinate we want to remember; usually to store a useful camera position

We use the methods in @tree to modify and search through the assets.

## Nodes

Asset trees all start with a root node that is just a reliable placeholder. 

The object nodes are the leafs of the tree - there are no nodes below an object.  The parent node of an object node is a 'branch node' that describes the geometric transform that will be applied to the object.  (See the [asset transform page](Asset_transforms).)

The tree structure in the assets slot is simple, consisting of two cell arrays. Here is a very simple asset tree.

```
>> thisR.assets

ans = 

  tree with properties:

      Node: {3×1 cell}
    Parent: [3×1 double]
```
The @tree class assigns each Node an ID, which is simply the index of the node in the tree. This tree has three nodes; each has a Parent. The Parent is an integer that is the ID of its parent node. 

We illustrate examples of [asset trees in this page](Asset_tree_examples).

## Node naming

Nodes in the tree have names. ISET3d uses a naming convention for the nodes.

A **branch node** that contains the transforms will have a name that ends with a '_B'

    XXXXID_nodeName_B

The name has four digits (e.g., 0031) followed by the string 'ID'.  The four digits are the node number in the @tree. These branch nodes represent information about the geometry of the objects and lights below the node in the tree.

The nodeName itself can be quite complex, depending on the set of assets in the scene.

**Object nodes** represent the shapes and materials. They are the leafs of the tree. The nodeName ends with a '_O'.

    XXXXID_nodeName_O

Again, the four digits and 'ID' are the the node number in the @tree. The nodeName usually has at least one, and sometimes several, extra three-digit number (_YYY_) that describe how this object might be part of a bigger object. For example, a branch might contain several objects that are all part of a car (tire, windshield, trunk ...).  The **YYY_nodeName** part of the name might look like this

    001_fordCar, 002_fordCar, 003_fordCar ...

Each of these car components may be on its own branch (e.g., below 001_fordCar_B). In addition there could well be a **branch node** that applies to all of these different objects and thus applies to all of the components. Such a branch node might have a name such as 1234D_wholeFordCar_B.

There are additional reasons why a three-digit number is sometimes inserted into the nodeName.  In the case that we have multiple instances of the same object (i.e., copies of the object) we distinguish the instances by inserting an additional 3-digit number, so the nodeName part alone might be

    001_001_fordCar

In addition, when the object shape is defined by a mesh ply-file, we may have another number corresponding to the mesh file name.  Here is a particularly complicated entire nodeName.

    0015ID_004_001_ChessSet_mesh_00004_O

To help find specific nodes, we use the method piAssetSearch.  For example, in a typical scene that includes the Stanford Bunny, the object node may have different ID and other indices.  But we can find all the object nodes with bunny in the name this way:

    bunnyID = piAssetSearch(thisR,'object name','bunny');

Also, once you read assets into an ISET3d @recipe, it is possible to rename the object nodes.  You must preserve the ID, but you can change the *nodeName* part to be anything.  We don't do this much, but we do search on the key part of the nodeName quite a bit.

**Instances** These are copies of a shape that is defined by a defined **object**.  The position and size of each instsance can differ, so that the same car might appear in three different places with different orientations.  

**Lights** and **marker** nodes are leaves of the tree.  The lights are, well, lights.  The marker nodes are used to denote certain positions that we may want to use for placing cameras or other objects.

## Node structs

You can see the slots in a node struct by running piAssetCreate.  For example

```
>> piAssetCreate('type','branch')

ans = 

  struct with fields:

               type: 'branch'
               name: 'branch'
               size: [1×1 struct]
              scale: [1 1 1]
        translation: [0 0 0]
           rotation: [4×3 double]
    concattransform: []
             motion: []

>> 
```
Or
```
>> piAssetCreate('type','object')

ans = 

  struct with fields:

               type: 'object'
               name: 'object'
    mediumInterface: []
           material: []
              shape: []
              index: []

>> 
```

### The light node

Lights can be quite complex (see piLightCreate).  A light node, that stores the light struct defining the light proroperties, is created this way.

>> piAssetCreate('type','light')

ans = 

  struct with fields:

    type: 'light'
    name: 'light'
    lght: []


## The marker node

This is a special construct that we use in combination with Blender.

When we are designing a scene in Blender, we place a Blender marker (hence the name) at positions we want to remember, say for later viewing the scene.  Blender exports these markers, and we read the marker positions and put them in the asset tree using piRead(). We can later find these positions and place the PBRT camera there to render.

```
>> piAssetCreate('type','marker')

ans = 

  struct with fields:

               type: 'marker'
               name: 'marker'
               size: [1×1 struct]
              scale: [1 1 1]
        translation: [0 0 0]
           rotation: [4×3 double]
    concattransform: []
             motion: []

>> 
```

On to [Asset transforms](Asset-transforms).