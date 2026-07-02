# ModKit Material / Shader Guide

## Important

To match the main game's look, create Material Instances from the approved game Master Materials.
Do not create new Master Materials or custom shaders for Workshop maps unless the game developer explicitly allows it.

## Approved Master Materials

- Not configured. Developers should set `ApprovedMasterMaterialPaths` in `CreateModKitTemplate`.
- : `/Game/Materials/M_MasterSurface`
- : `/Game/Materials/M_MasterPaintable`

## Mod author steps

1. Find one of the approved Master Materials in Content Browser.
2. Right-click it and choose `Create Material Instance`.
3. Move the Material Instance to `/Game/Mods/UserMap01/Materials`.
4. Edit only exposed parameters such as BaseColor / Normal / Roughness / Metallic.
5. Assign this Material Instance to StaticMesh assets.
6. Before cooking, use Reference Viewer to confirm references are valid.

## Do not

- Create new Master Materials in the mod folder.
- Add Custom HLSL nodes or expensive World Position Offset.
- Use different Shading Model / Blend Mode from the main game.
- Override important game assets with the same path.

## Naming examples

- `MI_UserHotelMap01_Wall`
- `MI_UserHotelMap01_Floor`
- `MI_UserHotelMap01_PropsWood`
