# Man on the Moon

A free browser game inspired by the lunar-cleanup loop: you are sent to the Moon with a toothbrush. Sweep lunar dust, fill your storage, deliver it to the depot, launch shipments to get paid, and upgrade your tools until the Moon shines.

Original code, art and text. Not affiliated with Moon Sweepers or DragDrop Games.

## Play
Open `index.html` (or the deployed site), click to lock the mouse.
- WASD move, mouse look, Shift sprint
- Hold mouse / Space to sweep
- Walk into the depot pad to sell dust
- B opens the upgrade shop

## Deploy on Vercel
Import this repo in Vercel with zero settings (static site).

## v2 improvements
- Dust grid is the source of truth: cleaned % is exact, 100% reachable, and
  the dust mask, storage, milestones, objectives and truck position all save.
- Helpers have their own storage, seek dusty areas and sell at depots
  themselves. Combo multiplier is banked with carried dust.
- Crosshair aiming, collision, Esc pause/settings, touch + gamepad controls,
  per-tool models/shapes/sounds, footsteps/engine/music.
- Zones with unlocks and tougher, richer dust; depot upgrades; conveyor belt;
  tracked objectives with rewards; ending + New Game+; minimap; cargo rocket.
- All balance numbers live in one CONFIG object in index.html.
- Online co-op is proposed (not built) in COOP_DESIGN.md.

## Co-op (2-4 players)

From the menu: enter your name, tap **Host co-op** and share the 6-letter room code (or Copy invite link). Friends enter the code and tap **Join with code**. You share one Moon, dust, credits and upgrades; each player keeps their own backpack and truck. The host must stay in-game; guests' solo saves are never touched.
