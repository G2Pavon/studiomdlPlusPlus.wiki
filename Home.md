# QC Commands in GoldSrc Studiomdl

QC commands found in the source code (ParseQCscript() function).

| Command   | Syntax                                   | Description                                                                                                          |
| --------------- | ------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `$modelname`     | `$modelname <model_name>`                            | Specifies the name of the output model file.                                                                            |
| `$cd`          | `$cd <path>`                                         | Sets the base path for source files.                                                                             |
| `$cdtexture`     | `$cdtexture <path1> [<path2> ...]`                     | Specifies paths to look for textures.                                                                               |
| `$scale`         | `$scale <float_value>`                               | Sets the default scaling factor for the model.                                                                    |
| `$rotate` | `$rotate <float_angle>` |  Rotates the model by <float_angle> degrees around the Z-axis. |
| `$controller`  | `$controller <index/mouth> <bone_name> <X/Y/Z/XR/YR/ZR> <start_value> <end_value>`     | Defines a bone controller, linking it to a specific bone.  |
| `$body`         | `$body <body_name> { ... }` or `$body <body_name> <studio_model>` | Defines a single body (also bodypart) and either loads a studio model or a group of studio models. |
| `$bodygroup`    | `$bodygroup <group_name> { ... }`                  | Defines a body group that holds multiple studio models.                                                                 |
| `$sequence`   | `$sequence <seq_name> { ... }`                     | Defines an animation sequence, which includes several options (see below).                                                                 |
| `$sequencegroup` | `$sequencegroup <group_name>` | Defines a sequence group for animations. |
| `$eyeposition`   | `$eyeposition <x> <y> <z>`                             |  Specifies the ideal eye position for the model. |
| `$origin`       | `$origin <x> <y> <z> [<defaultzrotation>]` | Sets the model's origin offset, which also includes a default Z-rotation. |
| `$bbox`        | `$bbox <min_x> <min_y> <min_z> <max_x> <max_y> <max_z>` | Defines the bounding box for the model. |
| `$cbox`        | `$cbox <min_x> <min_y> <min_z> <max_x> <max_y> <max_z>` |  Defines the collision box for the model.  |
| `$mirrorbone`  | `$mirrorbone <bone_name>`                          |  Marks a bone as mirrored across an axis. |
| `$gamma`      | `$gamma <float_value>`                          | Sets the gamma value for textures. |
| `$flags`         | `$flags <int_value>`                               | Sets the general flags for the model. |
| `$texturegroup` | `$texturegroup { ... }`                            | Defines texture groups (note: engine only supports 1 texturegroup)                                                                  |
| `$hgroup`       | `$hgroup <group_number> <bone_name>`                   | Defines hit groups for bones.                                                                              |
| `$hbox`        | `$hbox <group_number> <bone_name> <min_x> <min_y> <min_z> <max_x> <max_y> <max_z>` | Defines the hit box for a bone. |
| `$attachment`  | `$attachment <index> <bone_name> <x> <y> <z>`         | Defines a point where something can be attached.                                                              |
| `$renamebone`  | `$renamebone <old_name> <new_name>`                   | Renames a bone in the model.                                                                               |
| `$texrendermode`  | `$texrendermode <texture_name> <additive/masked/fullbright/flatshade>`  | Changes texture render mode. |

### $sequence (within {} block)

| Option    | Syntax (Approximate)                                   | Description                                                     |
| --------------- | ------------------------------------------------------ | --------------------------------------------------------------- |
| `deform` | `deform <options>`  | *(Unimplemented)*                                       |
| `event`    | `event <event_id> <frame> [<options>]`                     |  Adds a frame event.   |
| `pivot`    | `pivot <pivot_id> <start_frame> <end_frame>`                 | Adds a foot pivot.  |
| `fps`      | `fps <frames_per_second>`                             | Set the sequence's FPS.                                         |
| `origin`   | `origin <x> <y> <z>`                                     | Overrides the sequence's origin.                                       |
| `rotate`   | `rotate <z_rotation_angle>`    |  Overrides the sequence's Z-rotation.   |
| `scale`    | `scale <float_scale>`                                    | Overrides the sequence's scale.                                   |
| `loop`     | `loop`                                          | Marks the sequence as looping. |
| `frame` | `frame <start_frame> <end_frame>` |  Specifies start and end frames for the sequence. |
| `blend`  | `blend <X/Y/Z/XR/YR/ZR> <start> <end>` |  Sets blend animation info. |
| `node` | `node <node_id>` |  Sets entry and exit node to the same ID. |
| `transition` | `transition <entry_node> <exit_node>` | Sets transition nodes.  |
| `rtransition` | `rtransition <entry_node> <exit_node>`  | Sets reversed transition nodes. |
| `<X/Y/Z/XR/YR/ZR/LX/LY/LZ/AX/AY/AZ/AXR/AYR/AZR>`     |  Motion flag for animation. | Specifies which axes/rotation to extract motion from. |
| `animation`  | `animation <smd_file>`                                | Adds an animation from a smd file.                             |
| `<activity_name>`  | `<activity_name> <weight>`                      |   Sets the activity and weight to the sequence, uses `monsters/activity.h` and `monsters/activitymap.h`          |



### syntax:
works :white_check_mark: . (sequence duration: 0.85):
```
$sequence walk {
    "./anims/walk"
    fps 20
    loop
    ACT_WALK 1
    LX
    { event 1004 0 "common/npc_step1.wav" }
}
```

works :white_check_mark: :
```
$sequence walk "./anims/walk" {
    fps 20
    loop
    ACT_WALK 1
    LX
    { event 1004 0 "common/npc_step1.wav" }
}

```
works :white_check_mark: :
```
$sequence walk { "./anims/walk" 
    fps 20
    loop
    ACT_WALK 1
    LX
    { event 1004 0 "common/npc_step1.wav" }
}
```

works but now duration is 0.57 :white_check_mark: :interrobang: 
```
$sequence walk "./anims/walk" 
{
    fps 20
    loop
    ACT_WALK 1
    LX
    { event 1004 0 "common/npc_step1.wav" }
}
```

works :white_check_mark:
```
$sequence walk {
    animation "./anims/walk"
    fps 20
    loop
    ACT_WALK 1
    LX
    { event 1004 0 "common/npc_step1.wav" }
}
```

doesn't works :x: :
```
$sequence walk
{
    "./anims/walk" 
    fps 20
    loop
    ACT_WALK 1
    LX
    { event 1004 0 "common/npc_step1.wav" }
}
```

single-line sequence:

works :white_check_mark: :
```
$sequence walk { "./anims/walk" fps 20 loop ACT_WALK 1 LX { event 1004 0 "common/npc_step1.wav" } }
```
works :white_check_mark: :
```
$sequence walk "./anims/walk" fps 20 loop ACT_WALK 1 LX { event 1004 0 "common/npc_step1.wav" }
```
works :white_check_mark: :
```
$sequence walk "./anims/walk" { fps 20 loop ACT_WALK 1 LX { event 1004 0 "common/npc_step1.wav" } }
```

