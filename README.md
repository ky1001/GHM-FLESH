# GHM FLESH · Windows x64 modules

[Download the Windows x64 pack](https://github.com/ky1001/GHM-FLESH/releases/download/v2.4.7/GHM_FLESH_2.4.7_Win64.zip)  ·  [Verify the download](https://github.com/ky1001/GHM-FLESH/releases/download/v2.4.7/SHA256SUMS.txt)

**For GHM FLESH 2.4.7 in Garry's Mod.** These client modules accelerate mesh deformation, organ strip packing and soft bodies. The Workshop addon supplies the gameplay, materials and shaders. Standard GMod can also run the addon on its own with the Lua fallback.

| Module | What it does |
| --- | --- |
| `gmcl_ghmfl_nextgen_win64.dll` | Native model preparation, mesh damage, cutting, organ strip packing, prepared skin palettes and strand simulation. Includes the experimental RTX Remix bridge. |
| `gmcl_ghmfl_softbatch_win64.dll` | Updates multiple soft bodies in parallel with AVX2 vectorisation and a persistent worker thread pool. Replaces the need for the legacy soft module. |
| `gmcl_ghmfl_head_win64.dll` | Optional progressive head fractures, tissue deformation and moving fragments on supported models. Off by default. |

## What's new in 2.4.7

The Remix bridge now uses separate colour, normal, height and roughness maps for elemental damage, decay, insects and fluids. The wet film follows the character and can receive blood from PHYSblood. Head injuries and loose fragments have an optional native solver. Standard GMod still works without DLLs.

Coming from 2.4.6? Update NextGen. Keep SoftBatch 1.3.1. Install the head module only if you want the new solver.

## Install

1. Subscribe to [GHM FLESH on the Garry's Mod Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3861782298). Keep one copy of the addon enabled. Move any older loose tester builds out of the addons folder first.
2. Fully close the game. Use the Windows 64-bit client. In Steam, open **Garry's Mod → Properties → Betas** and select the x86-64 branch if needed.
3. Download **GHM_FLESH_2.4.7_Win64.zip** under release assets. GitHub’s two automatic source archives contain documentation only.
4. In Steam, right-click Garry's Mod and select **Manage → Browse local files**. The opened game folder contains a folder named `garrysmod`.
5. Extract the ZIP to a temporary folder. Back up any files with matching names. Merge the extracted `garrysmod` folder into the game folder, keeping the directory structure below.

```text
GarrysMod/
  garrysmod/
    lua/
      bin/
        gmcl_ghmfl_nextgen_win64.dll
        gmcl_ghmfl_softbatch_win64.dll
        gmcl_ghmfl_head_win64.dll
```

To enable the optional solver, choose **Progressive skull fractures** in the FLESH menu or run `ghm_flesh_head_solver 1`. Keep head gore enabled. Use `ghm_flesh_head_solver 0` to go back to the standard effects.

## Check in game

Start a new Sandbox map, spawn an ordinary citizen and damage it once. Run these commands in the developer console.

| Command | Expected result |
| --- | --- |
| `ghm_flesh_nextgen_info` | `ghmfl_nextgen 2.4.7` and `Native C++17 DLL` |
| `ghm_flesh_softbody_info` | `solver native` and `ghmfl_soft 1.3.1` |
| `ghm_flesh_head_solver_info` | `ready + volume` after enabling the optional solver on a supported client. |
| `ghm_flesh_menu` | Opens the FLESH settings. Choose Balanced or Lighter under Presets. |

The addon and its modules use separate version numbers. If you see the Lua fallback, check the client architecture, the paths above, and the native options in the FLESH menu. Fully restart after changing DLLs. Some armoured models have no soft body. Test on a citizen first.

## RTX Remix

Use an existing compatible Windows x64 GMod RTX installation with the addon mounted. Install the pack in **that client's game folder**. The nextgen DLL supplies the FLESH bridge. The pack does not install Remix itself. Enable ray tracing, load a map and run `ghm_flesh_remix_info`. Look for `active=true`. Material support varies by model and renderer. Standard Source rendering does not require this step.

Keep real deformation enabled. Check for `element atlas=true` and a nonzero wet film count after a hit. For normal and height maps use `ghm_flesh_remix_normals 1` and `ghm_flesh_remix_pom 1` before loading a map. Visible displacement depends on your Remix settings. The first run may take longer while maps are generated locally. Support varies by model and renderer.

## Experimental DX12 compatibility

With shaderapidx12 v1.3.3, use a separate game installation from Remix. Run `ghm_flesh_dx12_info` after a hit. This path uses simplified surface meshes and CPU blood effects. It omits deep deformation and the per-pixel tissue shaders. No renderer is bundled here.

## Remove

Close the game. Remove only the DLLs you installed from this pack, or restore your previous versions. Restart GMod. The Workshop addon remains installed. If a security product blocks a file, leave protection enabled and report the detection name and file hash to the developer.

## Rights

© 2026 GalaxyHighMarshal. All rights reserved for original GHM work. See [NOTICE.txt](NOTICE.txt) for personal use, redistribution and third-party terms.
