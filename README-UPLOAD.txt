GMAddon — GM Performance Add-on integration (FIXED)

Community catalog: 100 items (67 Addons + 33 Resource Packs).
GM Originals is separate from the community catalog:
- GM Addons: GM Performance Addon (one product, two builds).
- GM Resource Packs: GM Ultra Lite and GM Performance Visual Pack (two products, three visual builds).

Upload these files together to the ROOT of the GitHub Pages repository:
- index.html
- GM-Ultra-Lite-1.0.0.mcpack
- GM-Performance-1.21.x.mcpack
- GM-Performance-1.26.x.mcpack
- GM-Performance-Addon-1.21.x.mcaddon
- GM-Performance-Addon-26.x.mcaddon

The .mcaddon bundles each contain TWO .mcpack files: the script Behavior Pack and its matching Performance Visual Resource Pack. Importing the .mcaddon imports both. Standalone .mcpack files are included too.

GM Performance Addon commands (enable cheats / command permission):
/scriptevent gmperf:help
/scriptevent gmperf:scan
/scriptevent gmperf:cleanup preview
/scriptevent gmperf:cleanup confirm
/scriptevent gmperf:cleanup cancel

This is a modest Behavior Pack utility, not a renderer or RAM patch. It scans only when commanded. Cleanup removes up to 32 dropped-item entities within 12 blocks of the sole online player, only after preview and confirmation. This is permanent; check the preview carefully and back up the world first. It does not remove inventory items, mobs, XP orbs, or blocks. Actual FPS/TPS gains are not guaranteed.

No direct Minecraft client runtime test or FPS benchmark was performed in this environment. Test in a copy of a world first.

100 catalog entries: 13 new community addons link to their CurseForge project pages, not bundled files. Select the correct file and game version on the project page. New entries are labeled 26.70; check the author's compatibility notes. No in-game testing performed.
