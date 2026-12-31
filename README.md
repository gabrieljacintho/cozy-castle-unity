# Cozy Castle

Cozy castle tower diorama game prototype for mobile devices built with **Unity Engine**, **C#**, custom HLSL shaders, and AI-assisted development workflows.

## Technical Highlights

- **Custom URP / HLSL Shaders:** Custom multi-pass cel-shaded Toon shader (`Toon.shader`, `ToonForwardPass.hlsl`, `ToonLighting.hlsl`, `ToonOutlinePass.hlsl`) and stylized water shader (`StylizedWater.shader`).
- **Root-Motion Navigation & AI:** NavMesh waypoint patrol system combining root-motion animation with agent navigation (`RootMotionNavAgent`, `NavMeshAgentRandomPatrol`, `CharacterAnimatorController`).
- **Visual & Mobile Polish:** Angle-based material fading (`AngleFadeMaterial`), proximity-based lighting management (`LightProximityManager`), and responsive touch orbit/pinch-zoom camera (`CameraController`).

## Tech Stack

- Unity Engine, C#, URP, HLSL Shaders, NavMesh, Root Motion

## Controls

- **Camera Orbit:** Slide finger across the screen to rotate around the tower.
- **Zoom In/Out:** Pinch gesture.

## Video

https://github.com/user-attachments/assets/4341c7e6-4e76-44f7-aff8-b787bf489c5f

## Screenshots

<img width="360" alt="CozyCastle_Screenshot_01" src="https://github.com/user-attachments/assets/17ca4aae-5b62-4819-afd4-5620e76f0746" />
<img width="360" alt="CozyCastle_Screenshot_02" src="https://github.com/user-attachments/assets/e8372b7a-9dff-4f73-b24c-934483b398bb" />
<img width="360" alt="CozyCastle_Screenshot_03" src="https://github.com/user-attachments/assets/2dec1977-e9f0-4d21-9864-d8c3df78a084" />
<img width="360" alt="CozyCastle_Screenshot_04" src="https://github.com/user-attachments/assets/cf8b1b00-e8aa-4694-a655-2067292cfd75" />
<img width="360" alt="CozyCastle_Screenshot_05" src="https://github.com/user-attachments/assets/2e92f328-0a48-4ed4-a105-2ab0673a51e4" />

## Credits

- **Meshy** and **Tripo Studio** for 3D art generation
- **Claude**, **Cursor**, and **Windsurf** for AI-assisted coding
- **Gemini** and **ChatGPT** for image and prompt generation
- **Suno** for music generation
- **Unity Asset Store** for additional game assets
- **ClickUp** for task management
