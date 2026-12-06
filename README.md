# Pokémon Trainer Pose Exporter

**Turn rigged trainer models into static, editable 3D poses for digital sculpting, diorama composition and 3D printing blockouts.**

[![Platform](https://img.shields.io/badge/platform-Web%20%2F%20Android-176958)](https://leonsc24.github.io/Pokemon-trainer-pose-exporter/) ![Input](https://img.shields.io/badge/input-DAE%20%7C%20FBX%20%7C%20GLB%20%7C%20ZIP-blue) ![Export](https://img.shields.io/badge/export-OBJ%20%7C%20GLB-green) ![Status](https://img.shields.io/badge/status-experimental-orange)

**[Launch the web application](https://leonsc24.github.io/Pokemon-trainer-pose-exporter/)** · [Report an issue](https://github.com/leonsc24/Pokemon-trainer-pose-exporter/issues)

> The launch link assumes this repository is published using the name `Pokemon-trainer-pose-exporter` under `leonsc24`. The application is a separate project from the Pokémon Animation GLB Pose Exporter. It does not include or distribute game models or authentic game animation files.

## Overview

Pokémon Trainer Pose Exporter is a client-side, mobile-friendly 3D model viewer, procedural humanoid animation tool and pose baker. It is designed for rigged trainer models, including COLLADA (DAE) and FBX assets commonly distributed with separate textures in ZIP archives. The project bridges the gap between rigged character assets and static sculpting tools such as Nomad Sculpt and ZBrush.

Many character archives contain the mesh, materials, skeleton and skin weights but no recorded animations. A conventional static model converter may preserve only the rest pose, or may retain a skeleton without providing a usable way to pose it. This application provides twenty original trainer-style motions driven by the imported skeleton. If the asset already includes compatible animations, those remain available in the same animation menu.

The application can estimate anatomical bone roles from the spatial arrangement and hierarchy of an upright humanoid even when joints have generic labels such as `joint116`. It does not require every auxiliary joint to be mapped. The mapping is heuristic and should be verified before export, particularly for game-specific skeletons with unusual proportions or duplicate rigs.

## Features

| Feature | Description |
|---|---|
| DAE / FBX / GLB | Import compatible local models using Three.js loaders. |
| ZIP archive import | Discover model candidates in nested directories; select either DAE or FBX when both exist. |
| Texture resolution | Match local image references by relative path, case-insensitive path, suffix, then unambiguous filename. |
| Humanoid detection | Try descriptive bone names first, then geometry and hierarchy if needed. |
| Numbered joints | Estimate anatomical roles without relying on numeric joint IDs or a specific game skeleton. |
| Visual skeleton | Display joints and connections, highlight assigned bones and pick a joint in the viewport. |
| Manual correction | Assign roles through selectors, swap left and right, change the assumed axes, reverse facing, and rebuild motions. |
| Rig report | Export a JSON report of joint positions, parent indices, rest orientations and assigned roles for troubleshooting. |
| Procedural motions | Twenty reusable trainer-style animations; populated automatically when a complete mapping is detected. |
| Embedded clips | Preserve supported animations already present in the imported source. |
| Animation selection | Choose a clip from one dropdown; selection starts playback. |
| Pose inspection | Pause, scrub to 0.001-second increments, step by 1/30 second, orbit, zoom, fit, toggle grid or wireframe. |
| Pose baking | Evaluate skinning and morph deformation into static geometry. |
| Static OBJ | Export geometry and UV coordinates for sculpting blockouts. |
| Static GLB | Export geometry with compatible standard materials and textures where possible. |
| Local processing | Files are read locally; no asset-upload server or account required. |

## Quick start

1. Open the hosted application in a modern WebGL-capable browser such as Chrome for Android.
2. Choose a local `.zip`, `.dae`, `.fbx`, or `.glb` file you are authorized to use.
3. For ZIPs with multiple models, select the desired path in **Model inside archive**. If a trainer is supplied as both DAE and FBX, try either. For standalone DAE/FBX, select associated texture files or a supported texture directory and reload if necessary.
4. The application shows the rest pose and attempts to identify the rig. Check the rig status. If a complete mapping is found, twenty procedural clips automatically appear in the animation menu. Existing embedded clips are listed separately.
5. Choose an animation, such as **Poké Ball throw · overhand right**. It plays automatically. Pause, scrub or use the frame-step buttons to locate the exact desired pose.
6. Inspect the pose from several angles. If the pose is malformed, use the advanced rig tools described below.
7. Select **Export posed OBJ** or **Export posed GLB**. Only the currently evaluated pose is baked, not twenty separate files. The resulting model contains static geometry, not the original rig or animation tracks.
8. Import the exported model into a sculpting application for cleanup, detailing, remeshing and print preparation.

### ZIP layout example

```text
Trainer.zip
└── Trainer/
    ├── trainer.dae
    ├── trainer.fbx
    └── textures/
        ├── body.png
        ├── face.png
        ├── eyes.png
        └── other_texture_maps.png
```

DAE loading extracts referenced images from the archive. FBX loading prepares supported image candidates so the loader can resolve external references at parse time. Embedded FBX textures can also be handled by the FBX loader where supported. Exact path matching is preferred; ambiguous duplicate basenames are not guessed. Some FBX exporters discard directory information, which can limit texture resolution.

## Built-in animation library

The motions are independently authored procedural approximations intended to provide useful trainer poses, not reproductions of original game animation data.

| Category | Motions |
|---|---|
| Throws and interactions | Right overhand throw, left overhand throw, underhand throw, sidearm throw, send out Pokémon, recall Pokémon |
| Battle | Battle ready, point/attack command, sweeping battle command, dodge/side step, crouch/prepare to catch |
| Reactions | Fist-pump victory, both-arms-raised victory, slumped defeat, surprise, wave, confident hands-on-hips |
| Movement | Trainer idle, in-place walk cycle, in-place run cycle |

No separate animation export step is needed. Clips are constructed in memory and evaluated in the same player used for embedded animations.

## How automatic rig mapping works

### 1. Enumerate actual skinning bones

The importer traverses the loaded scene, finds skinned meshes and gathers their skeletal joints. Each joint's rest position, local rotation and scale are retained. The algorithm does not assume that a bone called `joint001` has the same meaning across games.

### 2. Identify anatomical roles

The application maps fifteen principal roles: pelvis, torso, head, left/right upper arms, forearms, hands, thighs, shins and feet. It preserves auxiliary joints such as fingers, hair, clothing and props. Those joints continue to inherit their parent's movements but are not independently animated by the procedural library.

First the mapper checks common anatomical naming conventions. If the result is incomplete or inconsistent with the hierarchy, it falls back to spatial analysis.

The spatial mapper normalizes the joint coordinates relative to the model's height and bounds, tests plausible lateral axes, and searches for bilateral limb chains. Each candidate is scored using approximate anatomical location, segment lengths, parent-child ancestry, left/right symmetry and continuity. The best complete candidate is selected. This is a heuristic optimization, not a trained anatomical AI or a guarantee of correct identification.

Conceptually, the scoring objective combines terms such as:

```text
cost = anatomical-position error
     + limb-length error
     + bilateral-symmetry error
     + hierarchy / skipped-joint penalties
```

A candidate must use distinct bones and satisfy the required ancestry relationships (for example, upper arm → forearm → hand). Rigs with unusual proportions, multiple disconnected skeletons, nonstandard rest poses, or ambiguous helper joints may still require correction.

### 3. Inspect or correct a rig

- Select **Skeleton: on** to see joints and connecting lines. Green points are assigned; yellow is the selected role's current joint; blue points are unassigned.
- Open **Advanced · inspect or correct bone mapping**. Select the anatomical role, press **Pick joint**, then tap the matching joint in the viewport. Orbit or zoom to distinguish overlapping joints. The numeric dropdowns remain available as a fallback.
- If the model is sideways, choose its up axis and shoulder axis, then press **Re-detect anatomy**. The mapper defaults to Y-up.
- If the left/right limbs are reversed, press **Swap left / right**. If throws travel backward, toggle **Reverse facing direction**.
- After manually editing roles, press **Apply corrected mapping** to rebuild the library. This creates clips in memory, not files.
- Use **Save rig report** to export the joint hierarchy and mapping for debugging. This resets the preview to the rest pose before reporting.

### 4. Generate motion in anatomical space

Each motion defines timed target directions for upper and lower limbs plus torso/head rotation and a pelvis offset. The application constructs a body-oriented coordinate frame from the mapped shoulders, pelvis and head. It rotates each segment toward the target direction in world space and converts the resulting orientation back into the joint's local coordinate space.

Quaternions represent the rotations. The generated keyframes are stored in Three.js `AnimationClip` objects, and the `AnimationMixer` interpolates their tracks. The source rest transforms are restored between generated keyframes to avoid accumulating deformation. The animation player evaluates only the selected clip and lets the user scrub through it.

This is procedural posing, not a full motion-capture retargeting, inverse-kinematics or biomechanics system. Foot contact and joint limits are approximate, and generated animations do not include Poké Ball props, finger motion, facial animation or cloth simulation.

## How a pose becomes a static model

A skinned mesh normally stores vertices in a rest/bind configuration. Bone transformations and weights determine their current positions. A simplified linear-blend-skinning expression is:

$$
\mathbf{p}_{\mathrm{posed}}(t) = \sum_{j=1}^{k} w_j \mathbf{G}_j(t)\mathbf{B}_j^{-1}\mathbf{p}_{\mathrm{bind}}
$$

Here $w_j$ is a joint influence weight, $\mathbf{G}_j(t)$ is the joint's evaluated transformation, and $\mathbf{B}_j^{-1}$ is the inverse bind transform. The full calculation also accounts for mesh bind transforms and supported morph targets. Three.js handles those details through the mesh's `getVertexPosition()` method.

The pose baker updates the scene transforms, iterates over the visible meshes and reads every evaluated vertex into a new position buffer. It removes skin indices, skin weights and morph dependencies, recalculates vertex normals, and retains each mesh's world-space transform. The output consists of ordinary static meshes, serialized by the OBJ or GLB exporter.

```mermaid
flowchart TD
    A[Local DAE / FBX / GLB / ZIP] --> B[Decode model and textures]
    B --> C[Read skeleton and skin weights]
    C --> D[Names or spatial rig mapping]
    D --> E[Generate trainer animation clips]
    B --> F[Original embedded clips]
    E --> G[Animation dropdown and timeline]
    F --> G
    G --> H[Evaluate selected pose]
    H --> I[Bake deformed vertex positions]
    I --> J[Static OBJ or GLB]
    J --> K[Digital sculpting / mesh cleanup]
```

## Export formats and print preparation

| | OBJ | GLB |
|---|---|---|
| Baked static geometry | Yes | Yes |
| Skeleton and animation retained | No | No |
| UV coordinates | Yes, if present | Yes, if present |
| Embedded textures | No | Where compatible |
| Typical use | Geometry-only sculpting blockout | Textured blockout or model interchange |

Neither format is automatically watertight or print-ready. Game assets may have intersecting surfaces, thin cards, transparency-driven details, disconnected pieces, or nonmanifold edges. Inspect, repair, solidify and remesh them before slicing. No automatic STL/3MF export or mesh repair is included in this version.

## Deployment on GitHub Pages

The web application consists of a single `index.html` plus this documentation. No build command, Termux server, Node.js installation or backend is needed to publish it.

1. Create a new public repository named `Pokemon-trainer-pose-exporter`.
2. Upload `index.html` and `README.md` to the root of the `main` branch. Do not upload only the enclosing ZIP or a folder containing these files.
3. Go to **Settings → Pages**. Choose **Deploy from a branch**, then **main**, **/ (root)**, and save.
4. Open **Actions** and check that the Pages deployment succeeds.
5. Launch `https://leonsc24.github.io/Pokemon-trainer-pose-exporter/` (or change the owner/repository components to match your repository).
6. On Android Chrome, use **Add to Home screen** to make a shortcut. This is a website shortcut, not an APK or an offline PWA.

If the website shows 404, verify that the deployment has completed, the URL uses `github.io`, the repository name matches exactly, and `index.html` is in the configured publishing directory. [Official GitHub Pages guide](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).

## Dependencies and privacy

- Three.js r180, loaded from jsDelivr; GLTFLoader, ColladaLoader, FBXLoader, OrbitControls, OBJExporter, GLTFExporter and supported glTF compression decoders.
- JSZip 3.10.1, loaded on demand from jsDelivr.
- A modern browser supporting WebGL, ES modules, local File APIs and Blob downloads.

Model and texture content is processed locally. External scripts and decoders are fetched from CDNs, so internet access is required; this release is not designed for offline use. External DAE/FBX texture references are resolved to local images, rather than automatically downloading remote textures. Self-contained GLB files are recommended; GLB with external references may not load correctly. Large FBX archives can use substantial memory because supported image candidates are decompressed before parsing.

## Validation and known limitations

- JavaScript syntax checked with Node.js.
- The spatial mapper was tested independently against synthetic 134-joint A-pose, T-pose and rotated-lateral-axis skeletons, including auxiliary joints, and an invalid one-joint rig. All fifteen expected roles were found in the synthetic valid cases (before the viewer's facing-side convention adjustment).
- No real Emma, Penny or other trainer archive was supplied for end-to-end testing. The Three.js dependencies could not be downloaded in the build environment. Rendering, FBX material decoding, pose motion and export have not been independently verified on a real model for this release.
- Automatic mapping is experimental. A valid hierarchy does not prove that the correct anatomical bone was picked. Always preview and correct mappings where necessary. Complex duplicate or disconnected rigs may not animate as intended.
- COLLADA and FBX loaders support subsets of their respective formats. Some shaders, material properties, unsupported image formats, animations and morph targets may differ or fail to load. GLB export may fail on incompatible compressed textures; try OBJ for geometry-only export.
- ZIP archives must be ordinary unencrypted ZIPs. RAR, 7z and nested archives are not supported. Large or untrusted archives can exhaust memory; use trusted files and avoid very large archives on phones.

## Credits and rights

Rendering and format handling are provided by [Three.js](https://threejs.org/) and archive decompression by [JSZip](https://stuk.github.io/jszip/). Pokémon and related characters belong to their respective rights holders. This is an independent, unofficial tool, not affiliated with Nintendo, Game Freak, Creatures or The Pokémon Company. No game asset or original game animation is included. Users are responsible for obtaining appropriate permission for the files they import and the outputs they use or distribute. The repository owner should choose a software license before inviting redistribution or contributions; this README does not grant a license to third-party assets.

## Technical references

- [Three.js FBXLoader](https://threejs.org/docs/pages/FBXLoader.html)
- [Three.js ColladaLoader](https://threejs.org/docs/pages/ColladaLoader.html)
- [Three.js AnimationMixer](https://threejs.org/docs/pages/AnimationMixer.html)
- [Three.js SkinnedMesh](https://threejs.org/docs/pages/SkinnedMesh.html)
- [glTF 2.0 specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)
