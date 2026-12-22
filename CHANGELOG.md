# Changelog

## 1.0.1
- Fix reconnects after players have generated different local emote caches.
- Use RayLink content declarations limited to the generated visual cache paths; required scripts and animation packets remain checked.
- Install through MO2 and rebuild the stand on both machines.

## 1.0.0
- First public release of the native GAMMA/RayLink adaptation.
- 157 dances, 209 compatible stock visuals and five animation families.
- Full-body movement for non-traversal dances; authored forward movement for traversal dances.
- TV Off, Sad Trombone and Hoop Master props; corrected Breakneck pose handling.
- Automatic chase camera and previous-view restoration.
- Removed the problematic FS append_path call triggering a Lua warning.
- Compact shared keys and lazily generated models; stock game meshes excluded from the downloadable package.
- Offline verification: 785 animation banks, 32,813 armor/emote lookups, 20 cache-generation scenarios and 25 controller/camera/movement mock scenarios. Earlier 0.7.4 co-op confirmed; live 1.0.0 testing pending.