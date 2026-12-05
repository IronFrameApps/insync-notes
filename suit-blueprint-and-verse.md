# Suit blueprint: rigging, flight, Verse starter (from JP, 2026-12-05)

Source: JP pasted. UNVERIFIED. The Verse below is a starter sketch, not known-good code. Compile it in UEFN and check every device and function name against the live Verse API digest before trusting it. The `using` lines lost their module paths in the paste, so they must be rewritten (typically /Fortnite.com/Devices, /Fortnite.com/Characters, /Fortnite.com/Playspaces, /Verse.org/Simulation, /UnrealEngine.com/Temporary/SpatialMath). Never StartSession on the PC; verify by compile.

Pairs with [[suit-stepin-pipeline]] (suit-stepin-pipeline.md) and JOBS-2026-12-04.md jobs 5 and 6.

## 1. Blender rigging (dual export)
1. Import the default Fortnite / UEFN Mannequin FBX as the size reference.
2. Model rigid plates (chest doors, back hatch, forearm/shin clamshells, helmet faceplate) as separate meshes with clearance gaps.
3. Export A, cinematic prop: hinge bones parented to the main skeleton (chest_door_L under spine_03), each plate 100% weight (1.0) to its own hinge bone, never auto/smooth weights. Two clips: SuitUp (open to closed) and SuitBreak (closed, plates fly open / drop).
4. Export B, wearable outfit: closed suit weighted only to the standard Fortnite skeleton (pelvis, spine_01-03, upperarm_l, ...), no extra hinge bones. FBX: Smoothing Face, Add Leaf Bones off. Import into UEFN as a Custom Character Outfit.

## 2. Flight choice
- Class Designer flight (Allow Flight on): double-jump to hover, free 3D movement. Best for hovering at eye level with giant bosses.
- Jetpack / thruster item: hold jump, fuel gauge, momentum arc. Best for short bursts, stops players camping out of reach.
- Recommendation: Class Designer flight at moderate speed (1.2x-1.5x) plus a Niagara thruster trail on feet/hands.
- This matches JP's rule: flight lives on the suit class, not the base character.

## 3. Verse starter (mech_suit_manager, creative_device)
Devices to wire with @editable: conditional_button_device (KeyButton, the 5-key turn-in), class_and_team_selector_device x2 (SuitClassSelector, DefaultClassSelector), damage_amplifier_powerup_device, creative_prop (SuitProp), cinematic_sequence_device x2 (SuitUp, SuitBreak), vfx_spawner_device (BreakVFX).

Flow:
- OnBegin: subscribe KeyButton.ActivatedEvent to OnKeysTurnedIn.
- OnKeysTurnedIn(Agent): if suit not active, spawn EquipSuitSequence(Agent).
- EquipSuitSequence: set IsSuitActive true, disable KeyButton, play SuitUpSequence, Sleep(duration of the SuitUp clip, example used 2.5 s), hide SuitProp, SuitClassSelector.ChangeClass(Agent), DamageAmp.Pickup(Agent), apply the Custom Character Outfit (left as a TODO in the paste), then loop every 0.1 s watching the fort_character: when shield <= 0 or the character is no longer active, call BreakAndEjectSuit.
- BreakAndEjectSuit: DefaultClassSelector.ChangeClass(Agent) (removes flight and outfit), teleport SuitProp to the player's transform, Show it, play SuitBreakSequence, teleport BreakVFX there and Enable it, set IsSuitActive false.

Things to check when compiling: fort_character shield getter name, IsActive failable call syntax, whether creative_prop has TeleportTo/Show/Hide in the current API, how to apply a custom outfit from Verse (the paste leaves this as a TODO and it is the hard part), and cleanup of the monitor loop if the player leaves.

## 4. Suit class settings
Max Shield 500, Starting Shield 500, Allow Shield Recharge off, Allow Flight on.

## 5. Optional
- Re-enable KeyButton after a cooldown in BreakAndEjectSuit so the suit can be re-equipped.

## Open design question for JP
This blueprint makes the suit BREAK when its shield hits 0 (player reverts to normal, prop falls apart on the spot). Earlier brief: keys reward the suit. Confirm whether the suit should be breakable or permanent once earned.
