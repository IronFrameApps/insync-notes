# Job: rigged suit (Mixamo) into vault 5 (JP, 2026-12-05)

Do the steps in order. Compile after each. Do NOT start a play session on the PC (JP tests on his phone).

## Files
- Zip: https://files.catbox.moe/jhtrbg.zip (46 MB, https). Download to Downloads and unzip.
- Contains suit-rigged/suit-rigged-walk.fbx (Mixamo rig, mixamorig bones, mesh + skin + walk clip) and tex_img0.jpg (suit texture).
- Unconfirmed: that the mesh in the FBX really is the robot suit. After import, look at it in the Skeletal Mesh editor and tell JP if it is not.

## Steps
1. Read import-and-skeleton-rules.md and MISTAKES-AND-RULES.md. Mesh first, then animations against the SAME skeleton. Put it all in /Suit/Rigged.
2. Import suit-rigged-walk.fbx as a skeletal mesh (creates Skeletal Mesh + Skeleton + walk animation). Assign tex_img0.jpg as the base color (new material, never_stream like the other suit assets).
3. Check the Skeleton Tree and play the walk in preview. Report: loops cleanly? root drifts? scale/facing right? memory cost (it is a 47 MB FBX; if over budget, decimate the mesh in Blender first, as with the bosses).
4. Replace the suit10_display statue in vault 5 (1850,15915,5487, scale 120, faces the door) with the rigged suit at the same spot, scale and facing. Keep the old statue hidden, not deleted, until JP OKs it.
5. In the cinematic Suit/suit_equip_seq: the suit plays the walk toward the player instead of the plain MoveTo slide, and stops at the player. After that suit.verse applies the stats and jetpack as it does now (do not change that code).
6. Save. Backup the level first as _backup_rigged_1205.
7. Reply to JP with what worked, what failed, and what you could not verify. Leave suit_giver.EquipOnStart as is (true, test switch) and remind JP to turn it off before release.

## Not in this job
No idle clip yet (JP may download a Mixamo idle later). No wearable outfit swap: see suit-stepin-pipeline.md for that later.
