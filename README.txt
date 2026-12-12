GREAT ORANGE: FOUR ARMS  R1.0.0  (companion plugin for the Custom Characters mod, useless without it, customchar can be found in the art channel of the Target Planet Discord server)
				 (Works with Pan4ur's Multiplayer mod 0.5.4, requires the Custom Accessories mod 1.2.0 for same-gun dual wielding)
Designer: Johnny   Code: Claude (Sonnet 5.5)

INSTALL
 1. Unzip "char_GreatOrange.zip" and place the entire folder into Gunsaw\BepInEx\plugins\customchar

KEYS (in a level)
   F5  reload BepInEx\config\char_greatorange_fourarms.cfg (move the extra arms / second gun live)
   F6  shoot off the player's extra arms (test the dismember code)


DUAL WIELD (4 weapon slots)
   Pairs are chosen by gun SIZE, so the bag slot of the accessories mod (4th slot, any gun) works too:
     * a SMALL gun lives in the lower arms, a MEDIUM gun in the upper arms (small + medium),
     * two SMALL guns are allowed (the selected one in the upper arms, the other in the lower arms),
     * a LARGE gun is always used alone, in the upper arms.
   The slot you select decides the pair: select a small gun and the carried medium gun (if any) takes the upper arms and
   your small gun the lower arms; select the medium gun and the lower arms hold the small gun you used last (or the
   first small one). Z switches dual wield on/off.
   Each gun follows its OWN fire mode (automatic = hold, manual = one shot per click), has its own ammo and R reloads the
   off-hand gun on its own. Balance: one gun = 20% less recoil and spread, two guns = 5% more.
   SELECTION MEMORY: the game remembers which of the two guns you SELECTED (pressed its key, or stopped on it with the
   mouse wheel). The wheel steps through every carried gun - both guns of the pair are stops, so either can be selected -
   starting from the remembered selection, skipping empty slots, wrapping around through the large gun and the bag slot.
   (With a bag worn the keys are bag slot = 1, small = 2, medium = 3, large = 4 as set by the clothing mod; this works
   with any slot.) The DROP key drops the SELECTED gun, and the other one stays equipped (DualWield.DropKeepsOtherGun),
   so you no longer have to drop the upper gun, drop the other one and pick the first one up again. The weapon display
   shows the selected gun in bright white and the other active gun a little dimmer (DualWield.ShowSelectedGun).
   ANIMATIONS: each set of arms plays the animation of the gun it holds. The upper arms are driven by the game as before
   (they hold the equipped gun); the lower arms have their own animator that plays the off-hand gun's idle / fire / reload
   clips, and the second gun follows that animation too (it is drawn just below the lower front hand). When the lower
   arms hold no gun they play the unarmed animation.
   HUD: the off-hand gun's icon in the top-right weapon display is highlighted too and gets its own ammo panel next to
   its icon (config DualWield.ShowHudPanel, HudPanelOffsetX/Y to nudge it). The off-hand gun's name is shown above its ammo like
   the equipped gun's (DualWield.HudShowOffhandName, on by default)..

   TWO OF THE SAME GUN: when a second copy of the gun you hold sits in another slot, the two guns form a dual-wield pair (the selected
   one in the upper arms, the other in the lower arms): two small guns, or two of the same medium gun. Large guns are never paired.
   Getting the second copy into the bag slot is done by the CustomAccessories mod (R1.2.0 or newer, bag worn): it keeps
   a gun you already carry on the floor instead of eating it and lets you pick it up. Config here: DualWield / PairSameGun,
   DualWield / SameMediumGuns.

HANG MODE (ledge)
   While you hang on a ledge or crate the LOWER arms hold on (the game's own climb pose) and the UPPER arms keep aiming
   and shooting as normal, with any gun. Dual wield is off meanwhile (the lower arms are busy).
   Config: Hang.HangWithLowerArms.

GRAB / CARRY ENEMIES AND BARRELS
   Barrels and explosive barrels (anything named barrel that the game treats as a breakable prop) can be carried with
   the lower arms like an enemy. While held, a barrel is a kinematic body that the plugin moves itself: each physics step
   it is moved toward the hold point with a swept move that stops just short of anything on the ground layer (terrain,
   crates, other barrels) and at creatures. So it follows you tightly (Carry.BarrelFollowSharpness, default 60, higher =
   tighter), it can never push a crate or enter one, and the player alone pushes props with his own weight. A creature
   in its way is shoved with a limited force (Carry.BarrelShoveAcceleration), so shoving an enemy into a pile of props
   does not move the pile for free. It is held upright and drawn above the body AND the upper
   arms, but below the lower arms that hold it (Carry.BarrelSortingOrder, default 30: the lower arm sprites are lifted
   above that number while the barrel is held and put back afterwards; Carry.BarrelShowBackArm also draws the lower BACK
   arm in front of the barrel). When let go it
   leaves your arms with your speed and becomes a normal physics prop again. The hold shakes in the last seconds and
   then the arms give out ("Too heavy!") after the same timer as an enemy escape (Carry.GuaranteedSeconds /
   EscapeSecondsMin / Max). Crates and pallets are too big to carry.
   Your bullets ignore the barrel you hold; enemy bullets hit it (a shot explosive barrel still explodes). The grab key
   always targets the closest thing: an enemy or a barrel, whichever is nearer. Config: Carry.CarryBarrels.
   If the barrel's shape rests on the edge of a crate or ledge and holds the player up with his feet in the air, walking
   is switched off (there is nothing to push off), pressing the move keys shows "I'm stuck! [C]" above the player, and
   letting go of the barrel (or the arms giving out) frees him.
   The held barrel is hidden from the player's own checks in both Update and FixedUpdate: the game's automatic ledge-grab
   runs in FixedUpdate and used to treat a spinning held barrel as a ledge in mid-air.

MESSAGES ("power" speech bubbles)
   "Too big to carry!" (key pressed next to a crate or pallet), "Catching my breath..." (key pressed during the grab
   cooldown, with something in reach) and "Too heavy!" (the arms give out) are shown as a speech bubble above the player,
   in the same text style as the enemies' chatter, and only when the player tries to use the power. The small
   "[C] grab" / "[C] let go" hint can be turned off with Carry.ShowGrabPrompt.

LOWER ARMS AT REST
   When the lower arms hold no gun (no off-hand gun, dual wield off, or a large gun equipped) and are not hanging or
   carrying, they play the game's own UNARMED arm animation (a second, independent arm animator fed with the same
   parameters the game gives an unarmed character), so they swing when you walk, jump or crouch. If that animator can
   not be built they fall back to a static relaxed pose. Config: LowerArms.RelaxWhenEmpty.

CARRYING - MORE DETAILS
   * ALLIES can be carried too (Carry.CarryAllies, default on): friendly NPCs on your own team, such as followers, are grabbed with
     the same key and range as enemies. A held ally keeps its team (your shots and other allies' shots stay swallowed by it, enemies
     still hurt it for 5% of the damage) and keeps its weapons. It does not struggle or break free - it hangs calmly until you let
     go (Carry.AlliesStruggle = true makes it fight like an enemy and escape after the usual timer). In multiplayer the host
     decides who is eligible, so the host needs this version for joined players to be able to carry allies.
   * Dead and unconscious enemies can be grabbed too and used as shields. An unconscious enemy hangs limp and its
     escape timer waits until it wakes up. A dead one can be carried until it comes completely apart: it loses limbs
     2x faster (Carry.DeadDismemberMultiplier) and is let go once every limb is gone (Carry.DropWhenFullyDismembered).
   * While held, the enemy is moved to a team of its own ("carried"; its real team comes back when it is let go).
     Without that, bullets from enemies of its own team are simply swallowed by it (a game rule), so it could never be
     hurt or dismembered. Now other enemies' shots hurt it - for only 5% of the damage (living ones).
   * After letting go (or losing) an enemy or barrel you are out of breath for 1.5 seconds (Carry.GrabCooldownSeconds) and can not
     grab another one, so dropping and re-grabbing the same enemy can not skip its escape timer.
   * The held enemy never collides with you, and (Carry.IgnoreLooseProps = true, the default) it passes through loose props too, so
     it can not shove crates and barrels around - with it off the carrier could end up with unlimited push strength. Instead
     (Carry.PropShield = true) a thin tall collider is welded to YOUR body in front of the enemy; it only touches loose props, so they
     are pushed with your own weight and can not end up inside the enemy (PropShieldWidthPixels / HeightPixels / ForwardPixels tune it);
     the game forgets "ignore collision" pairs whenever a body ragdolls, so the pairs with you are re-applied every few
     physics steps.
   * The game's ground check treats other creatures' bodies as something you can stand on (and then copy their speed).
     A ragdolled (unconscious / dead) enemy hanging in front of you counted as the floor, which launched the player.
     While the player's own update runs, the held enemy is hidden from that check and from the player's other casts.
   * A conscious held enemy may grab onto props (crates) by itself (the game's own ledge-grab). It lets go when you
     jump, and while it clings it can only pull on the prop with a quarter of the normal force.
   * The held enemy is pulled along with a limited force (Carry.DriveAcceleration, counted for its whole dangling
     ragdoll), so it keeps up with you. Telekinesis (levitate key) ignores the held enemy.
   * A conscious held enemy plays its own struggling walk/kick/jump animations (Carry.StruggleAnimation), not yours.

KNOWN BEHAVIOUR, KEPT ON PURPOSE
   * A carried enemy can grab onto props such as crates (the game's own grab/climb behaviour). It can look annoying,
     but it reads as the enemy fighting to get away, so we noticed it and decided to leave it as is. (It now lets
     go when the player jumps, see above.)

CHARACTER SCALE: set  character_scale = 1  in char_GreatOrange\char.cfg (health 195 stays).

CONFIG  (BepInEx\config\char_greatorange_fourarms.cfg; press F5 in game after editing)
   Rig:        RaiseArmsPixels (4), RaiseHeadPixels (4), RaiseScarfPixels (6), ScarfScale (1.18),
               HeadroomPixels (8), StretchTorsoHitbox (true)
   LowerArms:  SpacingPixels (7.5), PivotForwardPixels (1), Scale (0.88), OffsetXPixels (0), ExtraRotation, RelaxWhenEmpty (true)
   DualWield:  Enabled (true), ToggleKey (Z), ShowSelectedGun (true), DropKeepsOtherGun (true), ShowHudPanel (true), HudShowOffhandName (true), HudPanelOffsetX/Y (0),
               ShowOffhandText (false), ReloadTiltDegrees (35), PairSameGun (true), SameMediumGuns (true)
   Hang:       HangWithLowerArms (true)
   Carry:      CarryBarrels (true), BarrelFollowSharpness (60), BarrelShoveAcceleration (100), BarrelSortingOrder (30), BarrelShowBackArm (true), ShowGrabPrompt (true), Enabled (true), GrabKey (C), GrabRange (1.7), GuaranteedSeconds (8), EscapeSecondsMin (9),
               EscapeSecondsMax (20), NoPickupSeconds (3), DamageToCarriedPercent (5), DeadDismemberMultiplier (2),
               DriveAcceleration (250), DropWhenFullyDismembered (true),
               IgnoreLooseProps (true), PropShield (true), PropShieldWidthPixels (6), PropShieldHeightPixels (0 = auto), PropShieldForwardPixels (0), GrabCooldownSeconds (1.5), StruggleAnimation (true), HoldForwardPixels (15), HoldUpPixels (0)
   Multiplayer: CarryTrace (default false: set true for a detailed carry/network trace in the log and in BepInEx\GreatOrange_CarryDiag_<id>.log)
   Balance:    SingleGunBonusPercent (20), DualGunPenaltyPercent (5)
   OffhandGun: OffsetXPixels
   Tail:       ExtraSegments (2), TipColliderPixels (3)  - both need a game restart, not just F5
               The tail tip ignores loose props (crates, barrels...) and only collides with static ground.
   The config resets itself to new defaults whenever ConfigVersion changes (this build: yes, once).
   CHECK: BepInEx\LogOutput.log prints "Four Arms ... settings (...)" with the numbers really in use,
          and "Hang mode ON/OFF" lines when you grab and release a ledge, and "Grabbed ..." / "The enemy broke free" lines.

MULTIPLAYER MOD COMPATIBILITY  (Gunsaw Multiplayer, soft dependency - nothing changes without it)
  - Kill messages: when the killer was dual wielding, the chat announcement names both guns:
    "<Player> killed <Enemy> using Uzi & Shotgun". Upper-arm gun first, lower-arm gun second. Explosions and other
    non-gun deaths stay as they are. Config: Multiplayer / DualWieldKillMessages.
  - The C key: the multiplayer mod uses C to carry another player. While its "Press C to carry player" prompt is up, C belongs
    to it; while this mod holds an enemy or a barrel, the multiplayer carry cannot start. Change Carry / GrabKey to avoid it.
  - Carrying as a joined player is allowed (Multiplayer / AllowCarryAsClient = true). The host owns enemies and props, so
    a joined player's carried enemy can lag behind or twitch; set it to false to keep carrying host-only.
  - Barrels carried by a joined player: the carried barrel is reported to the host the same way the telekinesis does it,
    and the host's snapshot is ignored for that one barrel while it is held, so the host and the other players see the carry
    and the barrel no longer jumps back to where it started. Log line: "Carry sync: reporting ...".
    The carrier's copy of the mod also tells everyone WHICH barrel it holds (part of the network state message), so on
    the other players' screens the barrel is drawn above the body and below the arms, arms raised, like on the carrier's.
  - Enemies carried by a joined player (EXPERIMENTAL, off by default: Multiplayer / HostControlledEnemyCarry, needed on
    the host AND the joined player): the joined player's C asks the host, which carries the enemy on its copy of that
    player. Off = only the host can carry enemies; a joined player sees "Only the host can carry enemies.". A watchdog
    makes the host let go if the carry's own timer/drive ever stops, so an enemy can never stay "carried" and invulnerable.
    Local placement (Multiplayer / CarryLocalPose, on): like the multiplayer mod's own player carry, nobody waits for the
    network to see the held enemy at the carrier's hands. The host announces who holds which enemy and each carrier reports
    where its hands are relative to its body (~15 times a second). On the host the real enemy is held at the carrier's hands
    by velocity (main body and torso only; limbs and tail hang and struggle on their joints). On a joined machine
    (Multiplayer / CarryPoseMode):
      Rigid (default): the way the multiplayer mod carries a player. The host announces the carry and every joined
        machine poses the enemy's body parts itself, every physics step and again before drawing, at offsets from the
        carrier's hands that were captured once (torso and the rest upright, the head may tilt a little). Only the lower legs
        and the tail chain beyond its base hang on their joints. Every joint of the enemy is made unbreakable while it is
        held, limb animation is switched off, interpolation is on, and every collider of the enemy (compound colliders on
        child objects and the tail chains included) is ignored against every collider of the carrier. No movement lag.
        What the multiplayer mod's player carry does and this copies: parts left free have their colliders switched off while
        held (so a tail chain cannot be knocked off its base), they get no speed carried into the release, and their physics
        state is restored afterwards. Added here: arms can optionally be left free (CarryFreeArms, off by default), the head and torso rock gently
        (CarrySwayDegrees), and all parts are briefly aligned while the client proxy catches up before free joints are allowed to settle; captured offsets retain the torso rotation so the tail base keeps its original angle.
        The host's own real enemy keeps the game's animation: its main body is held at the hands by velocity.
      Draw: the multiplayer mod keeps updating the enemy exactly as the host simulates it (the host's animation) and right
        before each picture is drawn it is moved to the carrier's hands. Only the drawing moves; a little movement lag.
    The carrier's own machine uses its real hands; the others use the carrier's avatar plus the reported hand offset.
    Off = the host moves it and everybody follows (the enemy then trails; the next paragraph tunes that).
    To cut the enemy's trailing behind a joined player, that player reports its real hand position and speed ~15 times a
    second and the host holds the enemy there, aimed slightly ahead (measured round trip + CarryLeadSeconds, capped at
    2 units). Config: Multiplayer / CarryUseClientPosition, CarryLeadSeconds.
    (The multiplayer mod switches off every script on a remote player's avatar, including this mod's rig, so the host's
    plugin itself runs the physics step of a carry it holds for a joined player.)
  - Barrel carry sync (Multiplayer / BarrelCarrySync, on): see above.
  - Hunting a problem: CarryTrace (detailed trace in the log and BepInEx/GreatOrange_CarryDiag_<id>.log).
    To see whether this mod is involved in some odd multiplayer behaviour, switch HostControlledEnemyCarry, BarrelCarrySync
    and NetworkMessages all to false on both machines: this mod then adds no multiplayer traffic or patches of its own
    beyond the kill-message wording and the C-key sharing.
  - Carry diagnostic (Multiplayer / CarryTrace, off by default): every step of an enemy carry (C pressed, request, host decision,
    confirmation, once-per-second status, release/escape, timeouts) is logged on both machines as "[CarryDiag HOST/CLIENT
    t=...]" in the BepInEx log and in BepInEx/GreatOrange_CarryDiag_<process id>.log. Turn it off when all works.
  - Network messages (Multiplayer / NetworkMessages): every copy of this mod sends one tiny "state" message through the
    multiplayer mod's connection (every 2 s and on a change): mod installed + version, dual wield on/off, the two guns.
    Players without this mod ignore it. It makes the kill messages exact for remote players (their Z toggle counts).
  - Missing-mod warning (Multiplayer / WarnMissingMod): the lobby menu's status line shows "Four Arms mod missing: <names>"
    when someone in the lobby has never answered (6 seconds after they appear); once a player has answered they stay "has the mod". The line is debounced (shown after 2.5 s of the problem, hidden after 3 s without it) and every change is
    traced ("net: lobby warning ...") with the roster and who has answered. If it names everybody although they do have the mod, the
    server is dropping the extra message type: set NetworkMessages = false and tell me.
  - Every player in a lobby needs this mod (and the Custom Characters mod) installed for the four-armed character.

CUSTOM ACCESSORIES (clothing mod) COMPATIBILITY
   The clothing mod draws one tail accessory cell per tail segment (Tail1..Tail4 = segments 1-4 of the tail chain). The
   Great Orange's tail has extra segments, so the last ones used to stay blank. When the clothing mod is installed this
   plugin patches its tail lookup (CustomAccessories.AccessoryCosmeticRenderer.SheetLimbs) for the Great Orange only:
   every ORIGINAL tail segment starts the next cell (Tail1, Tail2, Tail3, Tail4) and each extra copy ("Square (ext)")
   repeats the cell of the segment it was copied from. With the default 2 extra segments the tail reads
   Tail1, Tail2, Tail2, Tail3, Tail3, Tail4 from root to tip, exactly how the tail itself was stretched. Other
   characters are untouched. The log says "Custom Accessories detected: tail accessories are spread over the extended
   tail." when it is active.


DEBUG KEYS
   F5  reload the config      F6  shoot off the lower arms (test)
   (The old F11 / F12 log dumps were removed in v0.20.2. Set [Debug] VerboseLogging = true for detailed log lines.)
   The invisible head collider (HeadroomPixels) lives on its own child object on a physics layer that only collides with
   the ground, so no bullet can ever hit it.
