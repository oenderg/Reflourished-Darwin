# Game notes (Reflourished 1.5.0)

What the game does that is not obvious, and the places in its code the driver relies on. Every
address here is a **guest virtual address in `libPVZ2.so` of the 1.4.2 build** (the one
`data/game-1.5.0.json` pins); a different build moves them all ([NEW-GAME-VERSION.md](NEW-GAME-VERSION.md)).
The driver turns them into callable pointers with `guest_code()` (code) and
`tl_aot_guest_data_ptr_any()` (data, e.g. vtables), and calls the game only on its own thread,
through a guard that turns a fault into a log line instead of a crash.

## Start-up

- **Do not change the screen size while the game starts.** The game's "original screen size"
  (a `{w, h}` pair at app object +0x86c) is the root of its geometry; it builds screen-sized things
  from it while it starts. If the host writes a new size there before the game is done, a few seconds
  later the game copies from an image that was never made (a null image in the copy at 0x1550050,
  fault 0x48) and crashes. The driver's `tl_pvz2_started()` turns true once the game has read the
  `prevent_load_game` setting (on the normal logo-screen path, right before it loads the save) and then drawn smoothly
  for 2 s (~9 s on a recent Mac); the Mac host holds the window's size until then, scaling the
  picture meanwhile. Holding back only that one write is not enough: the clicks then miss.
  Windows starts can skip that preference read entirely. There the driver also recognizes
  MainMenu installed at LawnApp +0xb00 (ShowMainMenu, 0x940210, after constructor 0x6a3f84),
  checking its vtable (0x2388368), then still requires the two smooth seconds. This is a
  read-only check on the game thread, not a timer declaring startup complete.
- **The game picks its art once**, from the size it starts at: the HD set (1536 lines) when the
  surface is tall enough (750 and 804 px tall did), the standard set (768) when it is small (551 did).
  The Mac host starts at least 804 px tall for that reason, then goes to the display's scale.
- `LawnApp::SetWidthHeight` (0x93ead0) runs once at start-up and derives the app's size from the
  original screen size; it never runs again. The resize path writes the new size into the app object
  (+0x86c, +0x744, and the app size at +0xf4/+0xf8 from the design height at +0x9c4).

## The board and the keyboard features

| Address | What it is | Used for |
|---|---|---|
| 0xce4d8c | the current board (null outside a level) | every keyboard action |
| board +0xe0 | board state; 5 = playing | the live-play check |
| board +0x6c8, 0x7dec64 | the pause registry, and the game's own "any pause reason" check | refuse while paused |
| widget manager (board +0x20) +0xe0 | the modal widget (null when nothing covers the board; +0xc8 is the keyboard focus, not the modal) | refuse behind popups |
| 0xaa1be8, 0x12d2374 | the seed bank and one packet in it | a seed key (1-4, Q W E R, then 5 and T for a ninth and tenth packet) picks a packet |
| packet vtable +0x90 | the packet's own pointer-down handler (vtables: SeedPacket 0x24b2940, SeedPacket_Tool 0x23af1f0 (conveyor tools, #46), HarvestableBoostPacket 0x24bbfd0; SeedPacket_Powerup 0x23c4760 is left out) | the pick itself |
| 0x761074 | the game's release decision for a new cursor (PlantCursor vtable 0x2491a60) | a second press cancels, like a second tap |
| board +0x408 | pending cursor; null when no item is held | read-only selection state |
| board +0x3f0..+0x3f8, cursor +0x30 | the active cursor vector, and the touch id a cursor is bound to (0: none) | a press waits while an unbound cursor is in the vector and nothing is pending (#48, below) |
| cursor vtables 0x2491a60, 0x24d8b60 | plant and shovel cursors, respectively | distinguish held plants from the shovel |
| cursor vtable 0x24896c0 | ToolPacketCursor: a conveyor's tool packet in hand (a PacketCursor like PlantCursor, packet reference at +0x38; the packet's +0x1a8 is the tool's name, e.g. `tool_projectile_bowlingbulb3`, in libc++'s long form) | the preview's TOOL kind, picture `IMAGE_UI_PACKETS_TOOLS_...` (#46) |
| plant cursor +0x38, packet +0x1a8 | managed reference to the packet, and its libc++ TypeName string, short or long form (names of 23 letters or more, like the Roman items' `zoybeanpod_miniboss_attack_melee`, are long: #49) | identify the held plant |
| cursor +0x20 | the cursor's "finished" mark, set first by the game's removal (0x760f6c) | an item that acts on its own press (the Roman Piñata items that send troops, #49) has finished its cursor right after the press: the key releases it like a tap does but holds nothing, and the preview shows nothing |
| plant cursor +0x28, then +0x38 | the cursor's animation and what it plays: a plant (the game's or the mod's) plays `idle`; an item that aims plays the game's reticle `banana_lock_recticle` | an aiming item's crosshair takes any lawn tile, without the plant placement question |
| 0x13ab0a0, vtable 0x24d8b60 | the shovel's pointer-down, and the shovel cursor | S |
| 0x11beef0, 0x14ea3cc / 0x14ea364 / 0x14ea3b0 / 0x14ea1fc | the iterator over the board's collectables (pool 0x48) | Space |
| 0x64f998 | a collectable's own "clicked" request (the game picks the flight and awards the value) | Space collects suns (vtable 0x2395208), real coins (0x23bb9b8), gems (0x2399d48), plant food (0x24250b8) and sprouts (0x24d5ce0) only; fake coins (0x23bbc18) and rewards are not accepted |
| 0x75a96c | a sun's value | the log line |
| 0x5beb44, 0x5c1788 | find a UI widget by name, and its rect in the app's design space | the pause button (`UIPauseButton`), the shovel, the seed tray, fast-forward, plant food and power-ups |
| 0x24b2dc0, +0x88 = 0x12300ec, +0x19a | FastForwardButton's vtable, its toggle (flips the byte at +0x19a and tells the game), and that state | F (`UIFastForwardButton`) |
| 0x24c21b0, +0x90 = 0x1311f90 | PlantfoodUI's vtable and its pointer-down (starts the counter's pickup) | Q (`UIPlantfood`) |
| 0x249dfa0, +0x90 = 0x1162138 | PowerupTimeUI's vtable and its pointer-down (selects the power-up) | Z, X, C (`UIPowerupHolder`, buttons named `UIPowerup`; 73 px wide, 98 apart, holder 308 wide for three) |
| 0x24bcf00 | the pause menu (`PauseDialog`); its rect is at +0x44 | Escape on the pause menu taps RESUME (82% across, 90% down) |

- **A cancelled key pick keeps listening for a frame.** The second press of the same key
  cancels, but the cancelled cursor stays in the active vector, unbound, until the board's next
  update. A press that reaches it first runs its pointer-down (0x760a98), which binds itself and
  calls 0xabc738 to promote the pending cursor; that is null, so the game dies at 0xabc764
  (issue #48: a key and a click in the same frame). The host holds that press back until the
  cursor is gone, one call in the tests.
- **Android's Back does nothing in a level** in this game, so Escape presses the pause button
  instead (and RESUME on the pause menu). Elsewhere it is Back.
- **Space's exact vtables are what keep rewards out.** Gems, plant food and sprouts share the
  sun's and coin's `Collectable` layout and their `Collectable::OnMouseDown` path (0x64f804 to
  0x64f998); their own classes only add the value/type members. A sprout is the level drop whose
  advice says "You found a sprout!" and sends it to the Zen Garden; the game's collected-listener
  for it (0x83d35c) adds one to a sprout counter at +0xd8. Level rewards, presents,
  stars, keys, notes and plant unlocks have different vtables and are never requested. Fake coins
  are a subclass of real coins but have their own vtable, so a tap's refusal is kept.
- **Fast-forward is the button's own toggle**, not a pixel: `FastForwardButton` vtable +0x88
  flips its state byte at +0x19a. Plant food and power-ups are taps on their own widgets, with
  the down now and the up a frame later. A power-up level with fewer than three buttons is
  detected from the holder's width compared with one button's (1.5, 2.9 or 4.2 buttons wide), so
  a key beyond the level's set is refused instead of tapping the lawn.
- Every action is refused, with a log line saying why, unless the board is live, nothing is paused
  and no modal is up. Never write the game's sun, currency or object state directly: call the game's
  own functions and let it do its bookkeeping.
- **Held item art.** In the 1.4.2 resource metadata a plant's packet picture is named
  `IMAGE_UI_PACKETS_<uppercase TypeName>`; the shovel picture is
  `IMAGE_UI_HUD_INGAME_SHOVEL_ICON`. The resource metadata supplies atlas rectangles, and the
  OBB contains the corresponding RGBA atlas data. These names and layouts are version-sensitive.
  Plant food uses the HUD button's leaf; the bank collect image is a glow, not the held leaf.

## Selected item at the pointer

The Mac reads a separate selection snapshot on the game thread after each frame. It uses the
same live-play predicate as the badges, resolves the plant cursor's packet and parent references
only when the pending pointer changes, and publishes the TypeName, shovel or plant food kind.
Plant food's pending cursor vtable is `0x241d3a0`. Unknown cursor classes are hidden. The host draws a passive
layer inside the game's Metal layer, and never changes input.

The Mac reads `PROPERTIES/RESOURCES.RTON`, `PACKAGES/PLANTTYPES.RTON`, and
`PACKAGES/PLANTPROPERTIES.RTON` from the player's OBB on a serial background queue. Each selected
TypeName supplies its PopAnim resource; there is no roster filter. Plant previews are composed
from the full animation parts, never from packet portraits, whose plant pixels are already cut
off at the card edges. The reader supports the 1536 RGBA, ETC1 RGB/A8 and ETC2 RGBA atlases.
Atlas indices follow resource order within the group, including differently named atlases
sharing that group.

The still uses the first resting frame (`idle_stage1`, `idle1`, `idle_small`, `idle`,
`idle_above`, `plant_idle`, `loop`, or `attack1`, in that order), or the initial visible display
if there is no resting label, so multi-stage plants such as Sun-shroom show their initial young
stage. Costume and plant-food armour selectors stay hidden for the default appearance. The canvas
includes all transformed parts, plus a transparent filtering margin. It preserves the authored
bounds and uses each plant's `ArtCenter` (`artCenter.x * 2.0`, `(artCenter.y - 14.0) * 2.0`) at
half scale to match the planted tile position (`0xe44374`).

Decoded atlases are released after each pose; a 24 MiB cache holds completed stills. The shovel
and plant food retain their HUD pictures from the 768 always-loaded atlas. Missing or malformed
assets hide the picture. The setting is on by default; `-showCursorPlant NO` disables it for a
test. `macos: complete cursor pose <plant>: loaded` confirms the new picture path, and
`TL_PVZ2_CURSOR_STATS=1` logs the overlay costs.

The pointer cross uses the board's input transform, not fitted screen coordinates. The game
thread reads app width/height `+0xf4/+0xf8`, app scale `+0x980`, board position `+0x44/+0x48`,
board scale `+0x460`, pivot `+0x464/+0x468`, and the resolved plant cursor parent's row offset
`+0xd4`. The shovel's grid uses no parent row offset. Board dimensions `+0xd8/+0xdc` bound the
cross. The host mirrors the rounding in board input `0xab21dc`, cursor input `0x760a98`, and grid
conversion `0x9b17d0` / `0x9b17f8`; it searches that forward mapping for tile edges. The game's
plant-specific row offset selects the row but does not shift its drawn band. For a plant, the host
posts the pointer's surface coordinate to the game thread, which calls the native placement check
`0x9ba7f4` with the tile, pending cursor reference `+0x40` and mode `+0x4c`. The service at
`0x256ad20` is lazily initialized using the game's own constructor `0x9b9a50`. The result is
rechecked on a tile or selection change and every quarter second while still; only the cross is
hidden on an invalid tile. Shovel and plant food retain their cross without this plant-only check.
While the board is not live,
including the level introduction, both pointer layers are hidden.
Plant pictures retain their authored size relative to the board throughout the game view,
including off the lawn. The shovel and plant food use 65% of a row height.

## In-level key badges

The Mac host can draw the current key on each control a shortcut works: the seed packets, the
shovel, fast-forward, plant food and the level's power-ups. It is on by default (Settings,
Keyboard, "Show keys in levels"), and with it off the driver's frame loop does one atomic load and
returns.

- **The snapshot.** `tl_pvz2_badges()` (in `husk-tl-pvz2.h`) publishes `live`, the surface size,
  the eight packet rectangles, shovel, fast-forward, plant food, up to three power-ups and a
  `conveyor` flag. Rectangles are in the surface's pixels, the same space the host uses for
  touches. `generation` moves only when something changed, so the host does no work on an
  unchanged frame; `live_at` is the driver's clock at the last `live` change, for the host's
  latency line.
- **Live means the keys work.** `live` is `guest_live_board_probe`: the host is not paused or in
  the background, the board is in state 5, the game's own pause predicate is false and the widget
  manager's modal (`manager + 0xe0`) is null. The seed chooser and cutscenes are board state 3, a
  popup is a modal, and leaving the level drops the board: all of them hide the badges.
- **Per-slot rectangles.** The cards are resolved through the seed bank's own getter and managed
  references (`0xaa1be8`, `0x12d2374`, then the UI registry), the same path the seed keys use;
  each card is a `UIWidget`, so its rectangle is `0x5c1788`. A card that is not there yet answers
  with a null reference, and the resolver faults if it is called: the resolver is guarded per
  call and runs outside the snapshot's batch, two cards a frame. `ConveyorSeedBank` answers the
  same getter, so conveyor packets are followed while they move.
- **The other controls** are found by name once per level and retried four times a second:
  `UIShovel`, `UIFastForwardButton`, `UIPlantfood`, `UIPowerupHolder` and `UIPowerup`. The
  power-up count comes from the holder's width against one button's (1.5, 2.9 or 4.2 buttons).
  A rectangle with no size or no part on the surface is not published.
- **A hidden control publishes no badge and refuses its key.** A level can leave a HUD widget in
  the tree with a normal rectangle and simply not show it (Ancient Egypt - Day 23 hides the
  shovel, plant food and power-up bar). `UIWidget` keeps the state in `m_flags`, the 32-bit field
  at `+0x90` that its class registration names (the registration function at `0x5bc2b4` passes
  `m_flags` at `w3 = 0x90`; the base constructor `0x5bcd64` starts it at `-1`). Bit 0 is the
  widget's own visible switch: the small setter at `0x5bfbbc` loads `[x0,#0x90]`, sets or clears
  bit 0 with `and w10,w8,#0xfffffffe` / `orr w8,w8,#1`, stores it back and tail-calls vtable
  `+0xd8`. Bit 3 makes the widget answer from its own bit 0 and ignore its parent (a popup shown over a
  hidden parent). `UIWidget::IsVisible` is vtable slot `+0xa8` (`0x5c1a18`):
  `ldr w8,[x0,#0x90]; and w19,w8,#1; tbnz w8,#3,hidden; cbz w19,hidden` -- the `hidden` label
  returns `w19 & 1`, so bit 3 skips the parent check rather than forcing hidden. Without bit 3 it
  resolves the parent from `m_parentPtr` at `+0x70` (an `RtWeakPtr<UIWidget>`; `UIWidget::AddWidget`
  writes it at `0x5be3c0`) through the UI registry (`0x14ead90`, `0x14f39cc`, `0x14f31a4`,
  `0x14ede00`) and calls the same `+0xa8` slot on it, so a hidden parent hides its children
  unless the child has bit 3. The hit test at `0x5c16c4` calls `+0xa8` before its rectangle test.
  The driver calls the
  same vtable slot in `guest_widget_shown` (`husk-tl-pvz2.c`), fail closed, for every published
  badge rectangle and before every keyboard shortcut. Measured on egypt23: `UIShovel` flags
  `0x00000004`, `UIPlantfood` `0x00000004`, `UIPowerupHolder` `0x0000000c`, `UIPowerup`
  `0x00000005` (visible itself, but its holder is not), `UIFastForwardButton` `0x00000005`
  (shown, so its badge and key stay). On egypt2 (a normal level) the shovel, fast-forward, plant
  food and power-up button read `0x00000005` (visible and input-enabled) and the holder reads
  `0x0000000d` (bit 3, visible on its own); egypt4 reads the same, so its badges stay.
- **Cost.** The probe and all rectangle reads share one guest-call guard per frame: the per-call
  guard is four `sigaction` calls, and a dozen of those cost more than the reads. The board's
  fields are read directly inside that guard, the design height is cached, and the HUD widget
  pointers are cached per level. `TL_PVZ2_BADGE_STATS=1` logs the average and worst frame.
- **The drawing.** Both hosts put the badge `CALayer`s inside the game's `CAMetalLayer`, positioned in
  its surface pixels. `tl_viewport_present` moves and scales that layer, so the window server
  moves the picture and its badges in one commit: a live resize cannot separate them, and a badge
  is clipped by the game's rectangle. The labels come from the same `UserDefaults` keys the
  keyboard reads, so a remapped key changes at once. The font size is 46% of the control height;
  the outlined yellow text uses the bundled level UI font, registered in-process with CoreText.
- **The iPad.** `guest_surface_scale` falls back to the root `UIScreen` widget's height when the
  app object cannot be read (iOS has no `guest_read`). The first hardware key press in a launch
  enables snapshot work and the overlay; GameController's keyboard disconnect disables both until
  another press. A Universal Control keyboard sends no disconnect (tried on iPadOS 27: GameController
  still reports a keyboard afterwards), so the labels stay until the app restarts.

## Touch IDs

A touch record's id is Android's: the finger's pointer index + 1 (`AndroidUIEventManager`:
`ident = getPointerId() + 1`), so one finger, the mouse among them, is always 1, and a second
finger held at the same time is 2. The driver gives each press the lowest id no finger holds
(`touch_id_for`). The mod's own code depends on it: the carnival minigame's hats (Caliginous
Carnival, issue #44) took no tap while the ids counted up with every press, and took the odd
one after a restart, when they were low again.

Moves are merged the way Android batches them: a move that arrives while the game has not yet
taken the finger's last queued move replaces that move's point (the first one's previous point
stays). A 1000 Hz mouse otherwise put 14 to 60 moves into each frame, and the seed picker's scroll
works per move, which on a translated x64 PC dropped it to about 40 fps (issue #36). On the Mac
with a 1000 Hz test drag: 11002 moves reached the game before, about one per frame after.

The game reads its input with `UI_ProcessEvents` in a loop until a call returns nothing, once a
frame. Merging alone was not enough with an 8000 Hz mouse: a seed-picker move costs the game enough
time that the next move was already queued by its next call, so the queue was empty after every
call, nothing merged, and the loop (and the frame) went on. A reporter's laptop dropped to 31-38 fps
in the picker at 2,400-3,000 moves a second. So each finger now gets at most one move per loop; a
second one stops the loop's hand-out (everything behind it waits too, keeping the order) and merges
until the next frame. On the Mac, an 8 s seed-picker drag at 8000 Hz handed out 24,531 moves inside
a single loop (7-18 fps) before, and one move per frame at 60 fps after (also at 1000 Hz).

## Block sizes

The game writes one byte past the end of a 664-byte animated object (a `PopAnimRig` at +0x10) as
Holiday Mashup's levels start. Android's allocator makes that a 768-byte block and the Mac's a
672-byte one, so the byte lands in slack. Windows' heap keeps its own header right after an
exact-size block, so the byte damaged it and a later free closed the game without a word
(0xc0000374, issue #45). `tl_malloc` on Windows (runtime/win/tl-win-compat.c) now rounds to
Android-like size classes: 16-byte steps to 128, four classes per doubling to 64 KiB, whole pages
past that. A guard build (a canary after each block, freed blocks held back and checked) found
nothing else written past an end in Holiday Mashup Day 3.

## Generated IDs

`Util_GetUUIDString` returns a fresh lowercase version-4 UUID per call, like
Android's `UUID.randomUUID().toString()`. The guest uppercases it where it needs
to and owns persistence. Existing saves keep their stored PCPID and quest IDs,
including IDs made by the old constant stub; there is no identity migration.
`TL_JNI_TRACE=2` logs generated UUIDs for testing.

## Local reminders

iPhone and iPad only: the Mac shows no reminders (no permission prompt, nothing scheduled; the
driver still keeps their data, as Android does when notifications are not allowed).

Android's `AndroidNotification.scheduleBasicNotification` stores `source`, `groupid` and the
game's serialized `userInfo` by notification ID. `fireAt` is an absolute Unix timestamp in
seconds (`0` means now); a positive `secondsInterval` repeats from that first fire time. If a
repeating time is already past, Android advances it to the next interval boundary. A past
one-shot is discarded. The receiver uses `title`, `message`, and its channel's sound, and puts
`userInfo` plus `notificationType=LN` in `data.fields` for the activity. The scheduled-data getter
returns those raw `userInfo` fragments joined with commas inside `[...]`, including `[]` when
empty; they are already serialized JSON, so they are not quoted again.

The driver keeps that list atomically in `pvz2-reminders.tsv` under the app data folder. Removing
one ID or all IDs cancels their pending local notifications and removes the list entries. The
Android `removeScheduledNotificationsBySource` implementation only removes matching list entries;
it does not cancel the AlarmManager requests, so the port preserves that behavior. The Android
group ID maps to Apple's notification thread; channel IDs select channel sound. Android's
channel names/descriptions, activity class, action and drawable icon have no direct UserNotifications
equivalent; the notification opens the app and its `data.fields` are restored through
`Info_SysGetIntentExtraDataString`.
The game's observed channels have empty sound names and use the system default. A named Android
raw sound is passed to Apple as a `.caf` resource name, but custom sound playback is unverified
because the app build does not bundle a converted sound resource.

At launch, the host reads notification authorization. If it is still undetermined, the host asks
for alert, sound and badge authorization once the game creates its notification channels (at
launch, while the app is active): Android 13 asks at that moment for apps that target SDK 31, as
this one does. A reminder scheduled before the answer waits for it. A denial leaves the reminder unscheduled and is logged. On iOS, a short background task
keeps asynchronous notification adds alive until UserNotifications accepts or rejects them.
`TL_PVZ2_NOTIFY=log` stores the reminder data and logs the computed UTC fire time and text, but
neither prompts nor schedules.
UserNotifications cannot repeat at an Android reminder's future absolute first-fire time and then
keep its interval. The port schedules the first fire only and logs the dropped repeat once per
reminder ID; the game re-schedules reminders on later background transitions.

## Nimble persistence

Nimble's `Persistence` stores Java-serialized `Serializable` values per
`nimble.persistence.<component>` scope and delays disk writes by 500 ms. The active game path stores
the birthdate as `java/lang/String`. The driver writes supported strings and boxed scalar values
to `nimble-persistence.tsv` in the host data folder with atomic replacement, and restores their
original Java types at the next process start. `setEncryption` remains a no-op, as in the port
before persistence was added.

## Import/Export (FilePickerHelper)

The title's Settings -> Import/Export Files menu calls five static methods on
`FilePickerHelper` through JNI. Android posts each call to its UI thread, opens the system
document picker and returns. The port queues the same request for a worker
(`husk-tl-pvz2-picker.c`), so the game keeps drawing, and the host presents its own picker
(`NSOpenPanel`/`NSSavePanel` on the Mac, `UIDocumentPickerViewController` on iPhone and iPad).

The paths are the ones libRFLib passes, relative to Android's
`getExternalFilesDir(null)`. Here that is
`<data>/sdcard/Android/data/com.ea.game.pvz2_rfl/files`.

| Menu row | Call | Path |
|---|---|---|
| Import Save | `importFile` | `No_Backup/pp.dat.imported` (the chosen file is copied there) |
| Export Save | `exportFile` | `No_Backup/pp.dat` (suggested name `pp_<timestamp>.dat`) |
| Import Quests | `importZip` | `No_Backup` (the zip's entries are extracted there) |
| Export Quests | `exportFolder` | `No_Backup/activequests` (zipped, suggested `activequests_<timestamp>.zip`, entries `activequests/...`) |
| Import Level | `importFile` | `No_Backup/CDN.1.5.0/levels/egypt1.json` |

Import Quests is an import like the other two: the host opens its picker for zip files only
(`UTTypeZIP`). Import Quests follows Android's `importZipToDir`: for each top-level name in the zip it
deletes that name under `No_Backup` before extracting, so a quests backup replaces
`activequests` rather than merging into it. Entries with a `..` component or a backslash are
skipped with a log line; a leading slash is treated as relative to `No_Backup`, as Android's
`new File(parent, child)` does.

After an import:

- **Save.** The profile loader in libRFLib (`libRFLib+0x404b44`) looks for
  `<save>.imported`, then `<save>`, then `<save>.bak`. `pp.dat.imported` therefore wins over
  the current `pp.dat` at the next load. It is not reloaded into a running title screen:
  the game reads it at the next start, then consumes it and writes a fresh `pp.dat` and
  `pp.dat.bak`. Restarting (or closing and reopening the app) shows the imported profile.
- **Quests.** The files are on disk as soon as the copy finishes; the game reads them when
  it next loads its quest state. Importing while the title is open does not rebuild the
  open quest UI by itself.
- **Level.** `egypt1.json` is a level override for Egypt level 1. The game reads the JSON
  when that level is loaded. The picker rejects non-JSON and files without a plausible
  `LevelDefinition` before replacing the existing override. On startup the same check
  preserves a rejected override as `egypt1.json.invalid.N` and lets the bundled level load.
  This is not a full semantic validation: a JSON level with missing or invalid references
  can still crash the game. Keep a backup before importing a custom level.

The suggested export name and the zip format match Android's `SimpleDateFormat`
(`yyyyMMdd_HHmmss`) and `ZipOutputStream`: directories have their own entries, files are
deflated when that is smaller and stored otherwise, and names are UTF-8.

## Web links

`Web_SysOpenURL` calls a host hook: AppKit's `NSWorkspace openURL:` on Mac,
UIKit's `openURL:options:completionHandler:` on iOS, on the main thread. Only
valid HTTP(S) URLs are accepted. The game's Help and legal URLs use those schemes;
email intents are a separate Java path, so this hook does not accept `mailto`.
`TL_PVZ2_OPEN_URL=log` validates and logs without opening another app.

The JNI result is false for refused URLs, failed launches or exceptions. The APK
actually returns true even in its catch block; the host deliberately reports those
failures. On iOS, true means the handler exists and the request was submitted;
a later UIKit completion failure is logged. Waiting for that completion would
hold up the guest while the main thread asks it to save on backgrounding.

## Profile name input

Android's `EditInputConnection` queues text records through `UI_ProcessEvents`: type 6,
action 0 = committed UTF-8, 1 = composing text, 2 = finish composition (empty payload),
3 = backspace (empty payload). Action 2 ends composition, not the field's edit. Return
is Android keycode 66. `HandleLostFocus` / `HandleGotFocus` concern app focus and touch
cancellation; they do not queue a text-field focus event.

Dismissing Android's keyboard goes through `AndroidSurfaceView.onKeyPreIme` to
`SexyAppFrameworkActivity.onKeyboardDismissedWithBackButton`, which only clears
`AndroidGameApp.mbIsKeyboardShowing`. Show sets it true; hide, dismissal and app focus
loss set it false. The native field polls `Device_IsKeyboardShowing`: false ends the
edit, validates the name and enables ACCEPT / SAVE. An empty field then shows
"TAP TO ENTER NAME". Sending characters alone leaves the edit open. On first
launch, ending a nonempty edit also opens Reflourished's "Skip Base Game Content"
prompt; answer it before pressing the now-enabled Welcome ACCEPT button.

The hosts must report dismissal through `tl_pvz2_keyboard_dismissed`, which clears
an atomic flag; only the game thread polls it and ends the edit. iOS reports both
editing-end and keyboard-hide notifications (the iPad hide key can leave the hidden
UITextField as first responder). On Mac, a click ends the previous edit before the
same click reaches the game, including a click on ACCEPT. Clicking the field can
start another edit. Return keeps its existing keycode 66 path.

iOS also ends the edit on any touch that begins inside the game, including when
a hardware keyboard supplies text without an on-screen keyboard. It clears the
flag before queuing the touch, then waits 180 ms before resigning first responder
(also for a guest hide request). A tap on the field makes the guest request the
keyboard again in that interval, so UIKit keeps editing without a hide/show flicker.

## Rendering and memory

- **The game never deletes its shaders.** It deletes programs but not the shaders attached to them,
  and it rebuilds three programs each time the app comes back from the background. `husk-tl-egl.c`
  deletes a program's shaders together with it.
- On macOS, Metal objects are autoreleased on the GL thread, which has no autorelease pool of its own:
  `husk-tl-egl-pool.m` drains one around every swap (without it, ~16 MB/h of growth).
- After coming back from the background the game shows its own pause menu.
- **The screen's cutout.** The game keeps its buttons clear of a camera hole or the Dynamic Island
  through `Graphics_GetSafeRect`: four insets (left, right, top, bottom), not a rectangle (a rectangle
  pushes the title's controls off screen). It reads them once, while it starts, in its own layout
  units: 600 to the surface's height (156 moved the map's buttons 208 px on an 804 px tall surface).
  Android passes half the larger side inset in both left and right. Hosts give the driver pixels
  (`tl_pvz2_set_safe_insets`) and the driver converts; the iOS host passes the part of the view's
  safe area that overlaps the game, left and right only.

## The mod's performance overlay

Reflourished's own (`libRFLib`, the `EnablePerfOverlay` setting). Its memory line asks the game's
platform layer for total memory (answered from `sysconf`: the real RAM) and used memory (live).
The runtime's made-up `/proc/meminfo` and `/proc/self/status` are not what it shows.

## Other things that cost time

- `Resources_GetAssetFileSize` must return -1 for a missing asset (0 hangs start-up).
- The game's ContentDownloader reads the CDN archive through zlib's `gz*` functions. The
  archive is gzip despite its `.tar` suffix; the HTTP bridge must pass its bytes unchanged.
- **Drawing a polygon trimmed to a rectangle** (0x1762604: renderer, rect `{x, y, w, h}` as ints,
  polygon with up to 100 corners of 32 bytes inline, the corners' pointer at +0xc80 and their count at
  +0xc88; x at +0, y at +4). It copies the corners and trims them against the left, top, right and
  bottom edges in four passes (0x1762a54 for the left and top edges, inside is `>=`; 0x17631ec for the
  right and bottom ones, inside is `<`; a side with both corners inside keeps its second corner, so a
  polygon wholly inside comes out unchanged and in order), then draws what is left as a triangle fan
  (0x1762190: renderer, 6, count - 2, corners, renderer+0x2c, +0x30). The News page calls it about
  50,000 times a frame (the whole news text, mostly outside the box): on ARM that holds 60 fps, but
  translated on x86-64 it held the page near 41 fps. The x86-64 driver hooks it and draws wholly-inside
  polygons and skips wholly-outside ones itself (runtime/win/README.md, "Where the x64 build spends
  its time"). The mod hooks neither function.

Android's package metadata in the pinned APK is version code `675`, version name `1.4.0` (separate
from the mod's `VERSION`). File-system resource getters return block count, available blocks and
block size for the volume containing the app data, matching Android `StatFs` units.

## Live CDN and the server clock

The shared `husk-tl-cdn.m` helper fetches HTTPS requests only to
`reflourished.ducnguyen.org` (also checked on redirects), using an ephemeral NSURLSession
with a 30-second idle timeout (as Android) and a 60-second total, since start-up waits on
the loading screen for the reply. The worker queues status, headers and body; `husk-tl-pvz2.c`
delivers the game's response/data/completion callbacks on its GL thread between frames,
with the same 16 KiB data chunks as Android. Other hosts still fail immediately.
Every URL on that host is fetched: the content archive, and on the title screen the news
list (`/cdn/mc_1.5.0.json`, read by RFLib's `GetAds`) and its banner pictures. Only
`/cdn/1.5.0.main.tar` has the local copy and fallback below; any other failed request is a plain
failure. Windows does the same over WinHTTP (`runtime/win/husk-tl-cdn-win.c`, no redirects
followed). Answering the news list with the archive leaves the title screen without banners.

**The response's `Date` is required even when the archive has not changed.** In 1.4.2,
`0x15398fc` reads that header, parses RFC 1123 GMT, and records the server timestamp;
`0x111b0d8` consumes it when `UseHTTPTime` is enabled. Clock state is at the singleton
pointer `0x256a010`: server epoch +0x48, synchronization frame +0x50, device-time mode
+0x64. `0x111b26c` checks synchronization; `0x111b408` reads server time. Thymed Events
check synchronization/device-time mode (`0x13ff3f0`); the market scheduler also uses this
clock. Serving only the tar bytes with an empty Date leaves timed content unavailable.

A successful gzip download atomically replaces `No_Backup/1.5.0.main.tar`; its real
headers and body hash are kept in `.cdn.plist` beside it. Startup retains that cache unless
a different bundled archive has a newer modification time. The last bundled hash in the
sidecar prevents the same old bundle from replacing a downloaded update on every launch.
A failed/timed-out download, invalid gzip or invalid Date falls back to the local tar,
with a fresh **device-clock UTC Date**, so offline events follow the device clock. Cached
headers are reused only when their body hash matches. `TL_PVZ2_CDN=offline` forces this
path without a network request. `TL_PVZ2_MAIN_TAR` overrides the writable cache path and
skips bundle staging, for tests with their own archive.

## The mod's own updaters (1.5.0)

Reflourished 1.5.0 updates itself on Android in two ways that our apps do not follow. Both
matter when choosing what a release of ours contains.

**The OBB.** The Android app's Java side (`ObbUpdater`, before the game starts) reads
`https://rsb.ducnguyen.org/live/latest.json`: the newest package's `time`, the links to its `full`
file and to a `patch` from the package before (`prev`), and their sizes and SHA-256. It downloads
the patches (or the full file) and `libRFLib` applies them (`rsbpatch`); the installed package's
time is kept in `obbTimestamp` beside the OBB. Our apps have no Java side: the hosts download the
one OBB that `data/game-<version>.json` pins and check its SHA-256, so a player stays on that
package until a release of ours pins a newer one. In the log this shows as
`UNIMPLEMENTED Java method FilePickerHelper.getObbDir()`, which is the intended answer.

**The mod's library.** `libRFLib` asks `https://reflourished.ducnguyen.org/libcdn/liblatesttimerelease`
(`timestamp`, `sha256_lib`) and, when it is newer than itself, downloads
`/libcdn/liblatestrelease.tar` (one file, `libRFLib64.so`) into the app's private folder; the next
start loads that file in place of the APK's (`FilePickerHelper.loadRFLibDebug`, three failed starts
drop it). The title screen names the library: `1.5.0-BASE` is the APK's, `1.5.0-R00` the first one
published this way (built 2026-11-14 22:07, SHA-256 `886fb10c...`). Our apps do not load new code
at run time (the library is converted and signed ahead of time), so `getPrivateDir()` stays
unimplemented and the game logs `DevLib: could not resolve the private data dir, skipping`. A
newer library is a new conversion with its own hook table: R00 asks for 453 hooks, one more than
BASE. R01 (built 2026-11-15 11:37, SHA-256 `9e1f1f5c...`) asks for exactly the same 453 sites;
a converted Mac run with `HUSK_HOOK_TRACE=1` confirmed none were missing. The driver has no
hard-coded libRFLib addresses to relocate; its game and cursor addresses are in the unchanged
libPVZ2. R01's read-only strings add `hollows` as well as changing the tag and build time.
R02 (built 2026-11-17 15:09, SHA-256 `74e44939...`, timestamp 1794958564) asks for the same 453
sites again (a `HUSK_HOOK_TRACE=1` Mac run, `aot-hook-sites.py --check`); its strings add
`ZombieSolarSageEnlightened`. R03 (built 2026-12-17 00:19, SHA-256 `47ad2bae...`, timestamp
1797484812) asks for 456: three new sites (`0x97fdc4`, `0xa42790`, `0xcb2a28`), none of them
functions the driver uses. Its strings add `roman_healer_veteran` and Beghouled pieces for nine
plants. The mod then rebuilt R03 without a new number (built 2026-12-18 22:51, SHA-256 `3d284a18...`,
timestamp 1797652291; the title screen still says 1.5.0-R03, only the build time under it differs). It
asks for the same 456 sites, and its strings add two Feastivus zombies' pictures
(`zombie_feastivus_cavalry`, `zombie_feastivus_queen_imp`). The mod's content updates (its CDN pushes) need no new build: the
game downloads `mc_<version>.json` and `<version>.main.tar` from the mod's server at every start.
A build pins one library (`mod_lib` in `data/game-<version>.json`, put into a copy of the APK by
`scripts/mod-lib.py`). The link names only the newest file, so a build that wants a given one
needs its own copy.
