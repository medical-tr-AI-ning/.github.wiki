The following guidelines were used during the active development of the project. They should be used as reference for future changes, although some information may be outdated.


# 3D File Conventions
This document uses Blender as the default DCC application.  
Feel free to add notes for other DCC applications as well.

## Format
For all 3D files we use the `.fbx` binary file format.

## Pipeline
We distinguish between two types of 3D assets further along in the pipeline:

- **Environment**  
  - Non-interactable  
  - Rooms, e.g., the dermatology
- **Items**  
  - Interactable  
  - E.g., a dermatoscope or, as a corner case, a dispenser

# Hierarchy

## For Environments
In each environment `.fbx` file, there are main collections named after the rooms.  
Additional collections are: **lights** and **colliders**.  

<img width="375" height="311" alt="blender-collections-1" src="https://github.com/user-attachments/assets/94f1a5dc-7356-49e4-90f9-e93d8b638117" />

_Note: You can create a “no export” collection that stays disabled during FBX export for objects like booleans that should remain inside your DCC app._

If an object has a correlation to another object, it should be subordinated as a child.  
Example: A `vase` that stands on the `chest-of-drawers` would be subordinated to it.

```
dermatology.fbx
├── examination-room_col
├── lobby_col
│   ├── room-architecture_col
│   ├── doors_col
│   ├── walls_col
│   ├── chair_sm_grp
│   ├── chest-of-drawers_grp
│   │   ├── chest-of-drawers_sm_01a
│   │   └── vase_sm_grp
│   │       ├── vase_sm_01a
│   │       ├── vase_sm_01b
│   │       └── vase_sm_01c
├── waiting-room_col
├── lights_col
│   └── lobby_ceiling-spot_li_01a
└── colliders_col
    └── collider_vases_sm_grp
```

<img width="388" height="384" alt="hierarchy" src="https://github.com/user-attachments/assets/7eba5d50-1da1-4971-a605-dc37abae47d9" />

# Naming Convention

## Objects
```
asset-name_objecttype_familynumber/variationletter
```

**Family Number:** Lists parts of the same asset (e.g., parts of the office chair).  
**Variation Letters:** Show variations of an asset (e.g., multiple pillows/vases).

Example:
- front-desk_sm_grp  
  - front-desk_sm_01a  
  - front-desk_sm_01b  
  - front-desk_sm_01c

### Object Type
- `_sk` — Skeletal Mesh  
- `_sm` — Static Mesh  
- `_li` — Light  

### Special Empties
- `_grp` — Group empty to which several objects are attached (e.g., multiple vases)  
- `_col` — Collection empty that bundles entire scene sections (e.g., lobby or waiting-room)

### Syntax
- No spaces  
- `snake_case` to separate elements like mesh type `_sk` or family number `_01`  
- `spinal-case` to separate asset names  
- No special characters or umlauts (ä, ö, ü)  
- Lowercase only  
- English only  

_Note: When importing an FBX, Unity uses the object name for the mesh. The actual mesh name from Blender is discarded._

<img width="397" height="81" alt="naming_object-mesh-material_annotated" src="https://github.com/user-attachments/assets/1acee41d-2db8-46b1-b9b0-e36cbfcf0fdd" />

## Colliders
**Prefix:** `collider_`  
Unity Collider objects are named after the object they serve as a collider for, e.g., `collider_vase_sm_01a`.

- For non-grouped objects, the collider is a child of the object.  
- For grouped objects (`_grp`), one collider is created for the whole group.  
- All collider objects are also in the Blender collection `colliders` for easier editing and overview.  
- All collider objects are assigned to the Blender material `TransparentCollider` (fully transparent, `Alpha = 0`).

<img width="386" height="482" alt="colliders-linked-under-each-obj_cropped" src="https://github.com/user-attachments/assets/aaf5f942-2bf0-4a74-8b76-c0d140e647da" />

Additionally, for entire collections (`_col`), there are simple box colliders prefixed with `colliderbox_`.  
These define basic no-go areas for performance optimization and are stored in the Blender collection `colliderboxes`.

In Unity, colliders can be configured in bulk:  
Search for `collider_`, select all results, and in the Inspector:

- Uncheck **Mesh Renderer**  
- Add a **Mesh Collider** component

<img width="623" height="499" alt="Unity-Collider_annotated" src="https://github.com/user-attachments/assets/99ba3fc9-2cb0-4ed9-b47b-1cfd1b5d6066" />

## Materials
There are two kinds of materials:

- **Shared materials (`ms_`)** — used across multiple objects, tileable, not UV-specific  
  - Example: `ms_wood`
- **Individual materials (`mi_`)** — unique to one object, may use baked textures or individual UVs  
  - Example: `mi_front-desk`

## Textures
The Unity HDRP Lit Shader uses three main types of textures.  
Using the vase as an example:

- `Vase_BaseMap.png`  
- `Vase_MaskMap.png`  
- `Vase_Normal.png`

**MaskMap Channels:**
- Red = Metallic  
- Green = Ambient Occlusion  
- Blue = Detail Mask  
- Alpha = Smoothness  

Textures should be saved in lossless `.PNG` format.  

To display the mask map in Blender, use a node setup like this:  
<img width="1184" height="691" alt="principled-BSDF-material-mask-map_annotated" src="https://github.com/user-attachments/assets/301e0ead-d7ab-4c4b-a235-e6f97fdb168a" />

## Rigs
**Suffix:** `_rig` for the skeleton object.  

Example:
```
lamp_rig
├── lamp_boneroot
│   ├── arm_01
│   │   └── arm_02
│       └── etc.
└── lamp_sk_grp
    ├── lamp-socket_sk_01
    ├── lamp-arm_sk_01
    └── lamp-arm_sk_02
```

## Lights
Lights are subordinated to the **lights** collection.  
Each light name is prefixed by the room name, e.g., `lobby_ceiling-spot_li_01a`.  
Reason: Unity’s Light Explorer does not display hierarchy.

## Origin
Each 3D asset should have a single root object (can be an Empty) defining its origin.  
This allows easy repositioning later.

The origin also acts as the pivot for rotation, so its placement should be logical.  
Examples for a table model:

- On an outer corner of the table’s footprint  
  <img width="400" alt="Blender_Origin_Corner" src="https://github.com/user-attachments/assets/24434660-2551-4cd1-ba78-bbd2c674a175" />
- In the center of the footprint  
  <img width="400" alt="Blender_Origin_Center" src="https://github.com/user-attachments/assets/c5538458-0377-439f-a80c-fe252a7afdde" />

## Orientation, Scale, and Export to Unity
All static environment assets are exported in one `.fbx` per scene.  
All dynamic or interactable items are exported individually and saved in the `Items` folder.

## Blender Export

### Variant 1 — Unity Auto Conversion
Unity automatically converts axes to its left-handed system.

1. Export from Blender using the built-in FBX exporter.  
   (For proper metallic values, use at least Blender 4.0.)
   
   <img width="568" height="335" alt="blender-fbx-export-settings_annotated" src="https://github.com/user-attachments/assets/ca8433d9-0771-4c0e-a562-63c1526535d5" />

2. Drag and drop the FBX into your Unity Project.  
   In the Import Settings:
   - Check **Bake Axis Conversion**
   - For environments, check **Generate Lightmap UVs**

   <img width="579" height="758" alt="unity-fbx-import-settings_annotated" src="https://github.com/user-attachments/assets/7ed87c65-280c-4119-ab21-13defa099016" />

### Variant 2 — Manual Axis Conversion
Manual conversion steps:
1. Rotate the model so the **negative Y** direction faces forward.  
2. Rotate -90° on the X axis.  
3. Apply rotation and scale.  
4. Rotate +90° on X to restore orientation.  
5. Export as FBX with **Apply Transform** unchecked and **FBX units scale** selected.

<img width="243" height="214" alt="Blender_Export" src="https://github.com/user-attachments/assets/7649d870-29d8-484f-833d-ad074ee1e6db" />

# Common Assets

## Important Notes
**DO NOT EDIT THE `Common Assets` PACKAGE BY HAND**

## Package Structure
https://docs.unity3d.com/Manual/cus-layout.html

## Versioning
Follow the [Semantic Versioning Standard 2.0.0](https://semver.org/lang/de/)

## Integration and Update
**Development Usage:** Clone *Common Assets* into the submodules folder of your main project.  
**Read-Only Usage (optional):** Add the package using the Unity Package Manager via the Git URL:  
`https://github.com/medical-tr-AI-ning/common-assets.git`

## Dependency Handling
Dependencies hosted externally must be added manually to the Unity project.  
Define the dependency in `package.json` and add the Git URL with version tag manually.

Example:
```
"dependencies": {
    "com.soupday.cc3_unity_tools": "1.5.2",
    "nl.jeffreylanters.tweens": "3.2.2"
}
```

## Unity Asset Structure
All assets must be placed inside the `Runtime` folder.

### File Types
- Mesh files (`*.fbx`)
- Textures
- Materials
- Sounds
- Colliders
- Animations
- Scripts
- Prefabs

### Folder Hierarchy
- `Runtime`
  - `Environment`
  - `Agents`
  - `Items`
  - `UI`

# Unity Workflow Guidelines

## Workflows and Important Notes
Actions that may break things or affect consistency.

### Asset Location
3D assets are stored in `Asset-Store > Runtime > 3DAssets`

### Example: Adding a New Asset
1. Ensure correct structure and naming in `.blend`  
2. Export as binary `.fbx`  
3. Import into Unity  
4. Create proper folder hierarchy  
5. Adjust materials and import settings  
6. Set up shader parameters  

Done!

### Example: Creating a Prefab
1. Drag `.fbx` into scene  
2. Structure prefab according to guidelines  
3. Save prefab to the correct folder  

### Example: Creating a Prefab Variant
1. Right-click prefab → Create → Prefab Variant  
2. Rename according to conventions  

### Example: Editing Prefabs
- **Isolation Mode:** Double-click prefab  
- **Context Mode:** Right-click → Prefab → Open Asset in Context  
- **Overrides:** Use the Inspector’s Overrides dropdown  

### Example: Committing Changes
Ensure you’re on the correct branch and submodule.  
Commit and push via Git as per standard procedure.

### Breaking Changes
Major structure changes require:
- Development in a separate branch  
- Coordination before merging  
- Version number bump  

## Things Not to Do
- Don’t reference files outside the *Common Assets* package.  
- Don’t modify materials in prefab variants directly.  
- Don’t unpack prefabs unless absolutely necessary.  
- Don’t push older *Common Assets* references to newer branches.
