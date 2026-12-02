Shader Bullet Holes - tutorial checkpoints (Unreal Engine 5.8, Substrate off)

HOW TO INSTALL
1. Close the Unreal Editor on the target project.
2. Paste the folder into the target project's root folder (the one with the .uproject),
   so the files land in  <Project>/Content/_Kokku/BulletHoles_Tutorial/...
3. Open the project. Open any level:
     CP1_OneHole/Lvl_CP1      - one hole (EditorPreview on)
     CP2_EightHoles/Lvl_CP2   - 8-slot system, edge noise, scorch, bare metal, heat 
     CP3_Tunnel/Lvl_CP3       - same block with UseTunnel
     CP4_Sticky/Lvl_CP4       - hole that follows (StickTo)

NOTES
- Each CP folder is self-contained: it only references its own assets and /Engine content.
- The target project must be UE5.8 or newer (assets saved in 5.8 do not open in older versions).
- Holes are written by each BP construction script on level load. If a hole looks missing
  after editing, move the BP actor slightly (or toggle EditorPreview) to rewrite its slots.

Vitor Molizane - Principal Technical Artist at Kokku
