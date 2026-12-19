# Gamepad and Android touch controls for OpenHeilig

**Implementation order: physical gamepad first; Android touch later.** No virtual sticks, on-screen buttons, controller glyphs or new HUD surfaces in the first pass. These layouts are references and port design choices, not claims about retail Sacred Gold.

## Evidence worth reusing

- [Goemon64Recomp Android v1.0.8: touch controls](https://github.com/ogdanimal/Goemon64Recomp-Android/blob/v1.0.8/docs/touch-controls.md) and [release notes](https://github.com/ogdanimal/Goemon64Recomp-Android/releases/tag/v1.0.8): Auto / On / Off, movable controls, size, opacity, sensitivity and haptics. Auto reacts to actual pad use; touch can bring the overlay back. Live finger state prevents stuck buttons; short taps are retained until an input poll. Its documented remapping/label mismatch is a reason to derive prompts from active bindings.
- [Link's Awakening recomp: mobile controls](https://github.com/peiikai/LASRecomp/blob/main/runtime/ui/mobile/touch_controls.mm): gameplay, inventory and map have different visible actions. Tapping an inventory item selects it directly. Its editor supports moving, resizing, hiding and resetting controls. Borrow contextual actions rather than reproducing a console controller silhouette.
- [DevilutionX targeting](https://github.com/diasurgical/DevilutionX/blob/master/Source/controls/plrctrls.cpp) and [action dispatch](https://github.com/diasurgical/DevilutionX/blob/master/Source/controls/game_controls.cpp): a source port rather than a static recomp, but the closest isometric ARPG comparison. Melee, ranged and item/object targeting are distinct. A primary press can be a world action or a menu confirmation, not both.

### Sacred 2: Fallen Angel (Xbox 360)

Source: [English Xbox 360 manual, printed pp. 16–17, 19, 22–23](http://download.xbox.com/content/4b4d07d1/0/sacred2-english.pdf#page=15). This is the original console release, not the Remaster.

| Control | Documented behavior |
|---|---|
| Left stick / L3 | Move character / opponent information |
| Right stick / R3 | Camera / reorient north |
| A, B, X, Y | Four assignable action slots; weapons (including weapon and shield), combat arts or combos |
| RT / LT | Switch the face buttons to action sets 2 / 3 |
| LB / RB | Interact or Collect All / action menu (attributes, inventory, arts, overview, quest log, mount actions) |
| D-pad | Up: Divine Gift; left, down and right: three assignable potion slots |
| Back / Start | World map and teleport, or close menus / options menu |

Useful here: separate world interaction and combat, reserve a directional potion shortcut, and reuse the existing menus. Do not copy the three action banks, camera behavior or Divine Gift into this pass.

### SacredBild (Sacred Gold)

Source: [SacredBild's controller documentation](https://github.com/kirides/sacred-bild/blob/main/docs/Controller.md). This is an SDL3-based mod for the Windows game, including Wine/Proton support, not an OpenHeilig dependency.

- Left stick issues the game's direct follow-the-cursor movement order without the initial pathfinding click; partial deflection walks. Movement alone never talks, attacks or picks up loot.
- A holds directional attack and reacquires after a kill; it falls back to interact, then a stationary attack. Right stick overrides left-stick aim. X casts the selected art; Y/B/RB/RT access arts 1–4, LT+A art 5, and LT+X/Y/B/RB/RT select weapons 1–5. LB stands still. D-pad up/down/left/right use healing, hireling heal, antidote and concentration respectively.
- In menus it uses a stick-driven cursor plus D-pad focus. Device prompts and remapping are optional implementation references. Reuse its separation of movement, aim and dispatch, not the cursor, Windows hooks, chord layout or prompt overlay.

## First implementation: physical controller

Keep retail mouse behavior unchanged. Use one active physical pad and the existing session commands; never move the mouse pointer or synthesize mouse clicks. The opening playable route is the acceptance target, not a full console-style menu redesign.

| Intent | OpenHeilig default (Xbox labels) |
|---|---|
| Move | Left stick, screen-relative; walk below half deflection outside a 24% radial deadzone; stop on release |
| Aim / attack / cast | Right stick aims; otherwise use movement direction or hero facing. A attacks an eligible hostile; X casts the selected art using normal art admission |
| Talk / open / collect | LB approaches a nearby visible NPC or unopened container; if neither is in reach of the selection, use the existing visible-loot command |
| Potions | D-pad left/down/right: heal/concentration/antidote through existing potion commands |
| Dialogue / pause | D-pad moves focus, A confirms dialogue and existing menu controls; Start opens the existing pause menu and B backs out |
| Follow-on shortcuts | Start resumes from pause; RB toggles inventory, View toggles the D-pad-pannable world map, Y opens combat arts, and D-pad Up runs Collect All. B closes the existing panels. |
| Journal and map | L3 toggles the journal; D-pad selects quests, LB/RB turn pages. Hold R3 for the local overview. In the world map, A places a center waypoint, X clears it and Y recenters on the hero. |
| Inventory | LB cycles backpack, equipment and HUD weapon focus and remembers the equipment slot. D-pad moves focus by position and reveals item details; A picks up or places; X uses, equips, removes or cancels a held item; Y toggles autosort. B cancels before closing. |

For Android later: left-thumb movement and direct world taps, separate simultaneous attack/art and context controls, direct inventory selection, and direct dialogue taps. Do not create a second world command path.

## Godot integration and failure modes

The local engine snapshot targets Godot 4.8 stable. The 4.7 references below document
the original design. Check the [engine's development status](https://github.com/openheilig/engine/blob/main/docs/development-status.md)
for implementation evidence; the acceptance steps here are not device results.

1. Bind gameplay buttons in `InputMap`, separate from camera `iso_*` and menu `ui_*`. Read stick events from the active device rather than merging devices through [`Input.get_vector()`](https://docs.godotengine.org/en/4.7/tutorials/inputs/controllers_gamepads_joysticks.html). Apply a radial deadzone, keep the magnitude for walk/run, and use the native isometric transform independently of the mouse.
2. Give each input source ownership of holds and releases. [`GameSession.steer_command` and `end_steering`](https://github.com/openheilig/engine/blob/main/world/game_session.gd) cancel pending interactions. An idle stick must not send zero continuously, and a stale release must not cancel a newer open/pickup order. Keep one-shot commands distinct from held movement. Display and execute the same target, subject to existing range, visibility and action checks.
3. Use [`InputEventScreenTouch.index` and `canceled`](https://docs.godotengine.org/en/4.7/classes/class_inputeventscreentouch.html) for finger ownership. Movement and casting must work simultaneously; releasing one source cannot release another's action. Route a touch or its emulated mouse event to gameplay, never both. On modal entry, disconnect or backgrounding, release owned inputs without issuing a destination or attack.
4. Use [`TouchScreenButton`](https://docs.godotengine.org/en/4.7/classes/class_touchscreenbutton.html) for simultaneous gameplay buttons, not menus: it is a `Node2D`, not an anchorable `Control`. Menus need [explicit focus neighbors and initial focus](https://docs.godotengine.org/en/4.7/tutorials/ui/gui_navigation.html). Extend the [dialogue release guard](https://github.com/openheilig/engine/blob/main/view/dialogue_view.gd) so confirming a choice cannot also attack the NPC underneath.
5. Keep the touch overlay separate from retail HUD art and zoom. Convert the [display safe area](https://docs.godotengine.org/en/4.7/classes/class_displayserver.html#class-displayserver-method-get-display-safe-area) into overlay coordinates. Aim for [at least 48 × 48 dp hit targets](https://developer.android.com/guide/topics/ui/accessibility/views/apps-views), not 48 reference-canvas pixels. Offer left-handed mirroring, size, opacity and reset. Reserve a way to reach settings without a controller; neither hover nor long-press should be required for essential actions.

## Acceptance

**Physical first:** enter the opening tutorial, steer and stop, confirm a dialogue, open the starting chest, collect its drops and use the exact healing bottle. Exercise attack and art independently. Hold the stick through a modal, focus loss, or disconnection; no stale movement resumes and a release cannot cancel an issued interaction. Switch between pad and mouse without a pointer warp. Run a Godot event-driven check and distinguish synthetic input from a real-device playthrough.

**Android touch acceptance:** repeat the route with touch only, including simultaneous movement and casting, interrupted touches and background/resume. Test a handset with a cutout and an Android handheld with built-in controls. Follow [Android's controller test checklist](https://developer.android.com/games/sdk/game-controller/testing_controller) for wired/wireless pads, trigger duplication and drift. Desktop results do not qualify Android input.

## Android emulator preview — rendering smoke only

Separate preview runs reported different Vulkan devices. One used the host
GPU; a SwiftShader run reported Vulkan presentation errors; a later
SwiftShader run logged sector initialization. The later log establishes that
world setup reached that point, not that frames presented reliably. These
were separate runs, not a controlled comparison of rendering backends.

Record the actual Vulkan device and verify visible presentation separately
from world initialization. Emulator startup does not establish handset
compatibility, touch acceptance, or performance.
