# Quick Start: Dynamic Model Loader

## What It Does

Players can load 3D models (GLB, glTF2, VRM) from URLs into orbs and attach them to avatar bones.

## Setup

### 1. Create Orb Prefab

- Create empty GameObject "DynamicOrbTemplate"
- Add Sphere primitive child at (0,0,0)
- Save to `Assets/bd_/AttachToMe/Prefabs/`

### 2. Create UI Canvas

- Add Canvas to scene
- Add `DynamicOrbLoaderUI` component
- Assign UI elements:
  - Toggle (World/Orb)
  - InputField (URL)
  - 4 Buttons (Cooldown: Off, 5s, 10s, 30s)
  - 3 Images (Cooldown notches)
  - Button (Load)
  - Text (Status)

### 3. Configure Loader

- Create GameObject "DynamicOrbLoader"
- Add `DynamicOrbLoader` component
- Assign orb prefab and GLB Loader reference

### 4. Optional: Network Sync

- Add `DynamicOrbNetworkSync` to loader GameObject
- Ensures all players see loaded models

## In-World Usage

1. Choose scope: **World** (full scale) or **Orb** (fit in boundary)
2. Enter model URL
3. Click **Load**
4. Wait cooldown if set (Off/5s/10s/30s)
5. Pick up orb and attach to avatar bone

## Scope Modes

- **World**: No scale limit, original model size
- **Orb**: Auto-scaled to fit within orb boundary

## Tips

✓ Use models < 5MB for best performance
✓ Test URLs are publicly accessible
✓ VRM models work great for accessories
✓ Configure cooldown to prevent spam loading

## Troubleshooting

| Issue                 | Fix                                     |
| --------------------- | --------------------------------------- |
| Orbs don't appear     | Check prefab assignment                 |
| Model won't load      | Verify URL is public                    |
| Network sync fails    | Ensure GameObject is networked          |
| Spring bones inactive | Verify VRM has VRMSpringBone components |

See [AGENTS.md](AGENTS.md) for architecture details.
See [IMPLEMENTATION.md](IMPLEMENTATION.md) for API reference.
