# Geometry nodes from Python

## Nodes or a script?

- **Nodes:** somebody wants to change it later with a slider, it follows a curve or a surface, or there are thousands of copies.
- **Script:** files, names, materials, export, or a shape that is made once.
- **Both:** the script builds the group, the person turns the sliders.

## A group from nothing

1. `group = bpy.data.node_groups.new("Scatter", 'GeometryNodeTree')`, `group.is_modifier = True`. Without the second line nobody finds it in the modifier's list.
2. The interface first: `group.interface.new_socket("Geometry", in_out='INPUT', socket_type='NodeSocketGeometry')`, the same as `'OUTPUT'`, then the settings with `NodeSocketFloat`, `NodeSocketInt`, `NodeSocketBool`, `NodeSocketObject`, `NodeSocketCollection`, `NodeSocketMaterial`. Give numbers a `default_value`, `min_value` and `max_value`, the others only the first. A slider from 0 to 1 is a `NodeSocketFloat` with `subtype = 'FACTOR'`; `NodeSocketFloatFactor` is refused. `new_panel("Settings")` groups them, as `parent`.
3. `group.nodes.new('NodeGroupInput')`, `'NodeGroupOutput'`, then the rest. Give each node a `location`, 200 apart, or all lie on one spot.
4. `link = group.links.new(a.outputs["Points"], b.inputs["Points"])`. A pair that doesn't fit raises no error. Check `link.is_valid`.
5. `mod = obj.modifiers.new("Scatter", 'NODES')`, `mod.node_group = group`, then the values.

For a scatter: `GeometryNodeDistributePointsOnFaces`, `GeometryNodeInstanceOnPoints`, `GeometryNodeObjectInfo` or `GeometryNodeCollectionInfo`, `FunctionNodeRandomValue`, `GeometryNodeJoinGeometry`, `GeometryNodeRealizeInstances`.

## The right socket

- Some nodes have a name several times. Set `data_type` first, then take the one that is on: `next(s for s in node.inputs if s.name == "Min" and s.enabled)`. The same goes for `node.outputs`. From 5.2 Random Value and Compare only have the sockets of the chosen type.
- Dropdowns became sockets in 5.0: on Resample Curve, Transform Geometry, Merge by Distance, Triangulate, Fillet Curve, Scale Elements. The value is the label: `node.inputs["Mode"].default_value = 'Length'`, even `'Bézier'` with its accent.
- Still properties of the node: `distribute_method`, `domain`, `data_type`, `operation`, `transform_space`.

## Fields

Position, Index, Normal and Random Value give no number but a rule that is worked out for every element. Python can't print it. To read it, put `GeometryNodeStoreNamedAttribute` in between and read `mesh.attributes["name"]` of the evaluated mesh. An input that has to be one number for all gets `structure_type = 'SINGLE'`.

## Zones

- **Repeat:** two nodes that you pair. `a = nodes.new('GeometryNodeRepeatInput')`, `b = nodes.new('GeometryNodeRepeatOutput')`, `a.pair_with_output(b)`. Only now do their sockets exist. `b.repeat_items.new('FLOAT', "Height")` adds a value that goes from round to round, `Geometry` is there already. The count is `a.inputs["Iterations"]`.
- **Simulation:** `GeometryNodeSimulationInput` and `GeometryNodeSimulationOutput`, with `state_items`. It builds on the frame before, so a jump to frame 20 shows a wrong state. Walk through all frames with `scene.frame_set`, or save and bake: `bpy.ops.object.simulation_nodes_cache_bake(selected=True)`.
- **For each element:** `GeometryNodeForeachGeometryElementInput` and `GeometryNodeForeachGeometryElementOutput`; the output has the `domain`.

## The modifier's values

Never guess `Socket_2`. A panel takes a number, too, and old groups say `Input_12`. Read it: `ids = {i.name: i.identifier for i in group.interface.items_tree if i.item_type == 'SOCKET' and i.in_out == 'INPUT'}`.

- **5.2 and later:** `s = getattr(mod.properties.inputs, ids["Density"])`, `s.value = 6.0`. From an attribute: `s.type = 'ATTRIBUTE'`, `s.attribute_name = "mask"`. In a panel: `layout.prop(s, "value", text="Density")`. The path for keys and drivers on the object: `modifiers["Scatter"].properties.inputs.Socket_3.value`.
- **4.5 to 5.1:** `mod[ids["Density"]] = 6.0`. In a panel: `layout.prop(mod, '["Socket_3"]', text="Density")`.
- **After it, in every version:** `obj.update_tag()`. Before 5.3, 5.2 LTS included, a value from a script changes nothing without this line, and ten exported variants are ten times the same.
- **One script for all:** branch on `hasattr(mod, "properties")`.

## A group that exists

You don't see the node editor. Have them run `for l in group.links: print(l.from_node.name, l.from_socket.name, l.to_node.name, l.to_socket.name)` and paste the result, or send a screenshot. Change nodes by name. A group used in several places changes in all of them: `group.copy()` first. What Blender complains about stands in `mod.node_warnings`.

## Out of Blender

Instances are no mesh. In a test GLB and FBX wrote the ground and left out every stone. End the group with Realize Instances before an export. For GLB, `export_gn_mesh=True` writes them as single objects instead; Blender marks it experimental. Count them: `sum(i.is_instance for i in dg.object_instances)`, with `dg` from `bpy.context.evaluated_depsgraph_get()`.
