# 3D Programming
NPL/ParaEngine provides a rich set of graphical API and libraries to create a sophisticated interactive 3D application.
ParaEngine used to be a full-featured computer game engine, it is now built-in with NPLRuntime.
ParaEngine implementation is C/C++ based. All of its API can be accessed via NPL scripts. 

## Rendering Pipeline
The rendering pipeline is hard-coded into `CSceneObject` class, but it is configurable to some extent. 
The main render function begins at `CParaEngineApp::Render()`, which calls the viewport manager's `render` function
A viewport manager generally have a single viewport, but in case of stereo display, it may have two or more.
```
m_pViewportManager->UpdateViewport(m_d3dpp.BackBufferWidth, m_d3dpp.BackBufferHeight);
m_pViewportManager->Render(fElapsedTime, PIPELINE_3D_SCENE);
m_pViewportManager->Render(fElapsedTime, PIPELINE_UI);
m_pViewportManager->Render(fElapsedTime, PIPELINE_POST_UI_3D_SCENE);
```
It will render 3d scene first, followed by UI objects and then some post rendering stuffs. 
All viewports share the same `CSceneObject` class and `CGUIRoot` class, and calls `CSceneObject::AdvanceScene` and `CGUIRoot::AdvanceGUI` respectively. 
`CSceneObject` is the main singleton class for managing all 3d objects in the world. 
The main 3d rendering pipeline is hard-coded in `CSceneObject::AdvanceScene`, roughly as below.
- draw mini scene graphs with their own render targets
- `PrepareRender()` and generate `sceneState` containing objects that should be rendered in this frame.
- objects with their own render targets
  - RenderSelection(RENDER_OWNER_DRAW);
  - render all reflection map in the scene. 
  - pOcean->UpdateReflectionTexture(sceneState);
  - `RenderShadowMap();` the global shadow map
  - BlockWorldClient::GetInstance()->PrepareAllRenderTargets(); prepare render target first for deferred shading if fancy graphics is enabled in block world.
- Draw Opache objects 
  - RenderSelection(RENDER_GLOBAL_TERRAIN);
  - m_pBlockWorldClient->Render(BlockRenderPass_Opaque);  draw opaque blocks
  - m_pBlockWorldClient->Render(BlockRenderPass_AlphaTest);
  - RenderSelection(RENDER_MESH_FRONT_TO_BACK); big static meshes
  - RenderSelection(RENDER_MESH_BACK_TO_FRONT); small static meshes
  - RenderSelection(RENDER_SPRITES);
  - RenderSelection(RENDER_CHARACTERS);  all animated characters
  - RenderSelection(RENDER_SELECTION);
  - RenderSelection(RENDER_SKY_BOX);
  - RenderSelection(RENDER_MISSILES);
  - m_pBlockWorldClient->DoPostRenderingProcessing(BlockRenderPass_Opaque); deferred shading for opaque objects so far
- Draw Transparent objects
  - m_pBlockWorldClient->Render(BlockRenderPass_ReflectedWater); 
  - m_pBatchedElementDraw->DrawBatchedParticles(true);
  - m_pBlockWorldClient->Render(BlockRenderPass_AlphaBlended); blocks with alpha blending texture
  - RenderSelection(RENDER_TRANSPARENT_CHARACTERS);
  - m_pBlockWorldClient->DoPostRenderingProcessing(BlockRenderPass_AlphaBlended); deferred shading for transparent objects
  - RenderHeadOnDisplay(0);
  - pOcean->Render(&sceneState);
  - RenderSelection(RENDER_MESH_TRANSPARENT);
  - RenderSelection(RENDER_TRANSLUCENT_FACE_GROUPS);
  - RenderSelection(RENDER_POST_RENDER_LIST);
  - RenderSelection(RENDER_PARTICLES, dTimeDelta);
- Call post processing callbacks in the NPL
- Draw debug objects
  - GetPhysicsInterface()->DebugDrawWorld();
  - RenderSelection(RENDER_BOUNDINGBOX);
- RenderSelection(RENDER_PORTAL_SYSTEM);
- RenderHeadOnDisplay(1); overlay objects


## Example 3D Projects
- [Paracraft](http://www.paracraft.cn): is a 3D animation software written completely in NPL with over half million lines of NPL code. 
- [Haqi](http://haqi.61.com): is a 3D MMORPG written completely in NPL with over 1 million lines of NPL code. 





