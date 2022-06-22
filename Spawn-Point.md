# Spawn Points

## Overview
Spawn Points can be placed in the world to randomly spawn in a number of an item. They include gizmos helpful to level designers, showing the area of effect, whether the spawner is selected in the hierarchy, and what item is going to be spawned. Spawn points instantiate nodes, which when enabled, will produce one item. The player will interact with these nodes directly instead of with the items.

Each Spawn Point [creates a sphere](https://docs.unity3d.com/ScriptReference/Random-insideUnitSphere.html), the size being determined by `transform.localScale.x` and will produce nodes on a 1:1 based on this value. The amount can be modified by adjusting the *density* field, which by default is set to `Average`. The values are:

| Density Label | Multiplier |
| ------------- |:----------:|
| Scarce        | 0.25       |
| Scattered     | 0.5        |
| Average       | 1          |
| Plentiful     | 1.5        |
| Packed        | 2          |

_*The number of nodes produced is floored to the nearest integer._

## Under The Hood

The `PlaceNodes` method is the meat and potatoes of the `SpawnPoint` class. It uses the `UnityEngine.Random.insideUnitSphere` property to create a random `Vector3` coordinate and then uses a series of Raycasts to find an object with the `Ground` tag. It replaces the randomly generated `y` coordinate with that of the `RaycastHit.point` and stores the value in an array. Once the array is filled, a node is instantiated at each coordinate in the array and fed the appropriate data from the object.

## Types of Nodes
There are different types of nodes, which determine the behavior of the spawned items.

**- Ingredient Node**: When an item picked up from one of these nodes, a timer will start, allowing the ingredient to "regrow". Ideally, models used for these items will have a skeleton that can be manipulated where a 0 value will look like a harvested version of the item and a 1 value will look like a fully matured version of the item.

**- Currency Node**: When the player collides with this node, the item is automatically picked up and the node is destroyed.

## How To Use
Insert a Spawn Point from the `Prefabs\Spawners` folder into the scene. In the `Spawn Point` component, assign a `GameObject` (usually, this will be a prefab) and a node type. You can adjust the density of the spawner here and the scale of the spawner from the `Transform` component. For objects with larger models, consider adjusting the `Distance Between Nodes` value.

You can test the functionality while in Edit Mode by enabling the `Spawn Point` component. Disabling the component will destroy all child objects of the spawner.

## Of Note
- The Spawner reacts to `OnEnable` and `OnDisable`, as it uses the `[ExecuteInEditMode]` attribute. See the [official documentation](https://docs.unity3d.com/ScriptReference/ExecuteInEditMode.html) for more information on this attribute.
