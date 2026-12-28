# GHM FLESH · Windows x64 modules

[Download the Windows x64 pack](https://github.com/ky1001/GHM-FLESH/releases/download/v2.4.6/GHM_FLESH_2.4.6_Win64.zip)  ·  [Verify the download](https://github.com/ky1001/GHM-FLESH/releases/download/v2.4.6/SHA256SUMS.txt)

**For GHM FLESH 2.4.6 in Garry's Mod.** These client modules accelerate mesh deformation, organ strip packing and soft bodies. The Workshop addon supplies the gameplay, materials and shaders. Standard GMod can also run the addon on its own with the Lua fallback.

| Module | What it does |
| --- | --- |
| `gmcl_ghmfl_nextgen_win64.dll` | Native model preparation, mesh damage, cutting, organ strip packing, prepared skin palettes and strand simulation. Includes the experimental RTX Remix bridge. |
| `gmcl_ghmfl_softbatch_win64.dll` | Updates multiple soft bodies in parallel with AVX2 vectorisation and a persistent worker thread pool. Replaces the need for the legacy soft module. |

## What's new in 2.4.6

NextGen 2.4.6 adds the mesh-attached wet layer for supported RTX Remix builds. Bleeding can spread along the surface after impact, with a separate control for clothing soak. Standard rendering includes normal maps for tissue layers. SoftBatch remains at 1.3.1.

If you already have the 2.3.6 download, replace the NextGen DLL. SoftBatch 1.3.1 can stay installed. Close Garry's Mod completely first.

## Install

1. Subscribe to [GHM FLESH on the Garry's Mod Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3861782298). Keep one copy of the addon enabled. Move any older loose tester builds out of the addons folder first.
2. Fully close the game. Use the Windows 64-bit client. In Steam, open **Garry's Mod → Properties → Betas** and select the x86-64 branch if needed.
3. Download **GHM_FLESH_2.4.6_Win64.zip** under release assets. GitHub’s two automatic source archives contain documentation only.
4. In Steam, right-click Garry's Mod and select **Manage → Browse local files**. The opened game folder contains a folder named `garrysmod`.
5. Extract the ZIP to a temporary folder. Back up any files with matching names. Merge the extracted `garrysmod` folder into the game folder, keeping the directory structure below.

```text
GarrysMod/
  garrysmod/
    lua/
      bin/
        gmcl_ghmfl_nextgen_win64.dll
        gmcl_ghmfl_softbatch_win64.dll
```

## Check in game

Start a new Sandbox map, spawn an ordinary citizen and damage it once. Run these commands in the developer console.

| Command | Expected result |
| --- | --- |
| `ghm_flesh_nextgen_info` | `ghmfl_nextgen 2.4.6` and `Native C++17 DLL` |
| `ghm_flesh_softbody_info` | `solver native` and `ghmfl_soft 1.3.1` |
| `ghm_flesh_menu` | Opens the FLESH settings. Choose Balanced or Lighter under Presets. |

The addon and its two modules use separate version numbers. If you see the Lua fallback, check the client architecture, the paths above, and the two native options in the FLESH menu. Fully restart after changing DLLs. Some armoured models have no soft body. Test on a citizen first.

## RTX Remix

Use an existing compatible Windows x64 GMod RTX installation with the addon mounted. Install the pack in **that client's game folder**. The nextgen DLL supplies the FLESH bridge. The pack does not install Remix itself. Enable ray tracing, load a map and run `ghm_flesh_remix_info`. Look for `active=true`. Material support varies by model and renderer. Standard Source rendering does not require this step.

After a hit on a citizen, check the wet film count. The first run may take longer while maps are generated locally. Support varies by model and renderer.

## Experimental DX12 compatibility

With shaderapidx12 v1.3.3, use a separate game installation from Remix. Run `ghm_flesh_dx12_info` after a hit. This path uses simplified surface meshes and CPU blood effects. It omits deep deformation and the per-pixel tissue shaders. No renderer is bundled here.

## Remove

Close the game. Remove only the two DLLs listed above, or restore your previous versions. Restart GMod. The Workshop addon remains installed. If a security product blocks a file, leave protection enabled and report the detection name and file hash to the developer.

## Rights

© 2026 GalaxyHighMarshal. All rights reserved for original GHM work. See [NOTICE.txt](NOTICE.txt) for personal use, redistribution and third-party terms.
