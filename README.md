# Entities Graphics: nothing renders with Domain Reload disabled

Unity 7000.0.0a22 (dbac4d68c4de) / com.unity.entities 7.0.0 / com.unity.entities.graphics 7.0.0 / URP 17.7.0

## Steps

1. Open `Assets/Scenes/Main.unity` (Camera + SubScene with one default-material Cube).
2. Enter Play Mode Options is enabled and **Domain Reload is disabled** in this project. Press Play.

- Expected: the cube renders.
- Actual: nothing renders, no errors. Happens on every play, including the first after Editor launch.
- Enabling Domain Reload makes the cube render every time.

## Workaround

While in Play Mode, clicking **Reimport** on the SubScene component's Inspector (under "Closed SubScenes") makes the cube render correctly.

## Evidence (`ReproEvidence/`)

- `fresh_launch_off_*`, `off_after_on_*`: Domain Reload disabled → empty frame.
- `on_*`: Domain Reload enabled → cube renders.
- `*.probe.txt`: the Play Mode world's `RenderMeshArray.m_Host` still references the Editor World's (destroyed) `RenderMeshArrayHost`, so `MaterialObjects`/`MeshObjects` are null and `GetFilteredRenderMeshArrays()` drops it. A separate live host loaded for the Play world is unreferenced. Both hosts have `CreatedInMemory == false` and the pending host ref-delta queue is empty.
