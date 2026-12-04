# Step-in mechanical suit pipeline (from JP, 2026-12-04)

Source: JP pasted. Unverified against current UEFN docs; check before relying on version numbers or rule numbers.

Dual-asset pipeline: an Animated Mesh Device prop for the open/close sequence, plus a Custom Character Outfit skinned to the Fortnite skeleton for gameplay. This avoids bone stretching.

## 1. Modeling and rigging (Blender or similar)
- Export the default Fortnite Mannequin / UEFN skeleton as a sizing guide so proportions and joints match.
- Model armor as separate rigid pieces (chest doors, back hatch, thigh/shin clamshells, helmet faceplate) with small gaps so they do not clip when rotating.
- Two rigs:
  1. Suit-Up rig (prop): extra hinge bones parented to the main skeleton (e.g. chest_door_L parented to spine_03). 100% rigid weights per plate. Animate standing open, then snapping shut.
  2. Wearable rig (outfit): the closed suit skinned only to the standard Fortnite skeleton (pelvis, spine_01-03, upperarm, etc.), no extra hinge bones.

## 2. Step-in sequence in UEFN
1. Place the open suit prop (animated Skeletal Mesh) with an Animated Mesh Device (or Scene Graph entity with mesh_component), starting in the open pose.
2. Trigger: Button Device or Mutator Zone inside the open suit, paired with a Cinematic Sequence Device.
3. On trigger: lock movement or snap the player into position (a hidden Chair Device with custom interaction text aligns the spot), then play the Level Sequence so the plates fold shut.
4. At the frame the faceplate closes, hide the prop and apply the closed Custom Character Outfit to the player via Verse (said to be supported from UEFN v44.00).

## 3. Caveats
- Fortnite Developer Rules (Rule 1.23 as quoted): custom outfits are production-ready, but islands that replace players' equipped Outfits are not eligible for Engagement Payouts unless the replacement is temporary and applied by a defined rule to everyone in a role (class or team).
- Memory budget: 100,000 units max. Bake seams, bolts and scratches into normal and roughness maps instead of modeling bevels.
- Sound sells the weight: Audio Player Device on the Level Sequence (clanks, servo whirs, hiss as the helmet seals).

## Fit with Circuit City
- Flight ability belongs to the suit, not the base character (see JOBS-2026-12-04.md job 6). Grant flight when the closed suit outfit is applied; remove it if the outfit is removed.
- The 5-key chain reward (job 5) should trigger this step-in sequence.
