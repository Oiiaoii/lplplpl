# Barry Playground (Android)
WebView app: offline Luau runner/debugger + offline 3D Studio (PC mode, Shift Lock, animations).
Build: push this folder to a GitHub repo -> Actions -> "Build Barry Playground APK" -> download artifact `BarryPlayground-APK`.
The page lives in app/src/main/assets/index.html (libs in assets/libs).

## 3D Studio (v1.9)
- Hitboxes: Ball/Cylinder are true round shapes, rotated parts use exact oriented boxes, fast falls use sub-stepping. Test/View tab -> Hitboxes draws the real collision shapes.
- Animation tab: keyframe editor for parts (position/rotation/size, loop, easing, auto-play). Plays in Play and Run; the player rides moving platforms.
- Test tab: Play, Play Here, Run (physics only), Stop, Hitboxes, Wireframe.
- Play emotes: Z wave, X dance, C cheer, V point (or the Emotes button).
- Explorer -> Lighting: ClockTime, Brightness, FogEnd, GlobalShadows, Ambient.
- Ctrl+C / X / V copy, cut, paste. Properties: Shape switcher, Mass, CastShadow, Rotate 90, Flip, Drop.

## 3D Studio (v2.0)
- FIX: tapping 3D Studio did nothing because the page crashed at startup (three.js was lazy-loaded but used immediately). three.js now loads from assets/libs at startup.
- New: Clipboard group (Paste/Copy/Cut/Duplicate), Increments (move/rotate/scale snap), 19 more materials + material picker, Reflectance, PointLight on parts.
- New: Terrain menu (Grass/Sand/Rock/Snow/Mud/Water/Lake/Hill/Mountain), Model tab (Ungroup, Reset Rot, Snap Grid, Mirror, Array), built-in Plugins (Array, Stairs, Random Colors/Rotation, Snap).
- New: Test > Pause, View > Stats / Field of View / Clear Output, Workspace.Gravity, StarterPlayer WalkSpeed/JumpPower (click them in Explorer).
- New: Explorer right-click / long-press menu, Ctrl+G / Ctrl+U / F2, real command bar (type `help`).

## 3D Studio (v2.1)
- Multi-select (Multi-select toggle, Ctrl+click, Select All / Ctrl+A) with Move, Delete, Duplicate, Copy/Paste, Group, Anchor, Lock, Color, Material.
- Align and Distribute, Weld / Unweld, Wedge and CornerWedge parts (real slope collision).
- Scripts now really run on Play and Run (Fengari Lua + Roblox shim bridged to the 3D world): workspace parts, Instance.new, Touched, Humanoid health/WalkSpeed/JumpPower, RespawnLocation, Velocity, require(ModuleScript), Heartbeat. Runtime changes revert on Stop.
- Toolbox: extra models (Fence, Ramp, Pyramid, Bridge, Lamp Post) and 9 ready-made script kits.
- Effects (Fire, Smoke, Sparkles), Decals (image from your device), property filter box, Export Roblox place (.rbxlx).

## 3D Studio (v2.2)
- Removed the Paste/Copy/Cut/Duplicate ribbon buttons. Use shortcuts (Ctrl+C/X/V/D), the Edit menu, or right-click / long-press in the viewport or Explorer.
- New shortcuts: Ctrl+A, Ctrl+G/U, Ctrl+K (anchor), Ctrl+L (lock), F2 rename, Alt+Arrows/PageUp/PageDown nudge, [ ] increment, G snap, M multi-select, F5 play/stop, F8 run, P pause, F1 cheat sheet.
- Rotate/Scale gizmos now move the whole multi-selection. Camera speed setting. Snap/FOV/camera settings are remembered. Tooltips show shortcuts.
