
# Features

The options in `BettermentImprovements.ini`, listed in the same order as the file.

## General

- **`Enabled`** - Turns Fusion Fix RDR2 on or off.
- **`Logging`** - Enables normal logging.
- **`DebugLogging`** - Enables more detailed logging for troubleshooting.
- **`Notification`** - Toggles an in-game notification.
- **`ScriptHookV2CrashFix `** - Disables ScriptHookRDR2 V2 broken settings known to cause crashes.
- **`SettingsMenu`** - Adds a Fusion Fix Settings menu allowing you to configure the entire mod in-game..
- **`MenuKey`** - The key used to open the Fusion Fix Settings menu.
- **`FramerateCap`** - Toggles framerate limiting
- **`FramerateLimit`** - Set the target frames per second when Framerate Cap is enabled.

## Startup

- **`SkipIntroSplashes`** - Skips the Rockstar intro splash.
- **`SkipLegal`** - Skips the legal screens at startup.
- **`StraightToStoryMode`** - Loads directly into Story Mode.

## Engine

- **`TextureCrashFix`** - Addresses crashes related to texture files.
- **`ExtendHeapLimits`** - Raises heap memory limits to help prevent allocation failures.
- **`ExtendPackfileLimits`** - Raises the packfile limit to help prevent loading failures and crashes.
- **`ExtendWeaponLimits`** - Raises weapon, component, and weapon model archetype capacities.
- **`ExtendStreamingPools`** - Expands streaming pools to help avoid pool exhaustion.
- **`ExtendAssetPools`** - Increases asset pool limits to improve stability and reduce pop-in.
- **`OptimizeStreamingMemory`** - Changes how streaming memory is allocated to reduce overhead and stuttering.
- **`TextureStreamingStutterFix`** - Reduces stuttering during texture and asset loading.
- **`ImproveTextureStreaming`** - Increases streaming read buffers to reduce asset loading delays.
- **`ExtendPedMemoryLimits`** - Raises pedestrian memory limits to reduce NPC pop-in.
- **`ImprovePopulationStreaming`** - Gives Story Mode population streaming a small budget increase.

## Shader

- **`ScreenSpaceShadowFix`** - Fixes screen space shadow shimmering and popping near the edges of the screen.
- **`ImproveShaderCaching`** - Prefetches the active graphics API pipeline cache at startup.

#### _Experimental:_

- **`ExpandSSRCoverage`** - Experimental attempt to expand screen-space reflection coverage. Vulkan only; currently buggy.
- **`SSROverscanScale`** - Controls the overscan scale for the experimental reflection feature.
- **`SSROverscanTestMode`** - Test mode for the experimental reflection feature. The modes are not documented yet.

## Gameplay

- **`DisableAutoAmmoPickup`** - Stops automatically picking up ammunition from bodies and dropped guns.
- **`DisableAutoHorseEquip`** - Stops weapons from being automatically equipped when dismounting during missions.
- **`DisableAutoHorseHolster`** - Stops weapons from being automatically holstered while riding.
- **`DisableOutOfBoundSnipers`** - Disables invisible snipers in certain restricted and out-of-bounds areas.

#### _Honor:_

- **`DisableHonorLossWhenMasked`** - Prevents honor loss from crimes committed while wearing a mask.
- **`DisableBodySearchHonorLoss`** - Prevents honor loss when searching bodies.
- **`DisableAntagonizehHonorLoss`** - Prevents honor loss from antagonizing NPCs.
- **`FixSelfDefenseHonorLoss`** - Prevents honor loss when fighting back against someone who attacked first.
- **`DisableHonorSystem`** - Locks your current honor level so it cannot increase or decrease.

#### _Bounty:_

- **`DisableBountyWhenMasked`** - Prevents bounties for crimes committed while masked.
- **`FixSelfDefenseBounties`** - Prevents bounties for defending yourself against an attacker.
- **`DisableBounties`** - Disables new bounties without removing the wanted system.

#### _Horse:_

- **`FixHorseFollowBehavior`** - Improves horse following so your horse is less likely to fall behind or get stuck.
- **`DisableHorseAutoJump`** - Stops automatic horse jumping. Manual jumping still works.
- **`DisableHorseWhistleDistance`** - Removes the distance limit when whistling for your horse.

## Player

- **`DisableFirstPersonAutoRun`** - Makes walking the default in first person.
- **`QuickLootBodies`** - Uses faster fallback animations when looting bodies.
- **`QuickLootAnimals`** - Uses faster fallback animations when looting animals.

## Weapons

- **`DisableEmptyAutoReload`** - Prevents automatic reloading when a weapon runs out of ammunition.
- **`DisableAutoReload`** - Disables automatic weapon reloading.
- **`DisableDeadEyeAutoReload`** - Prevents weapons from automatically reloading in Dead Eye.
- **`DisableForcedScope`** - Removes forced scope use on rifles such as the Carcano and Rolling Block.
- **`DisableHitmarkers`** - Removes hitmarkers when shooting enemies.
- **`DisableReticleHighlighting`** - Stops the reticle from changing color when aiming at an enemy.
- **`DisableArrowTrails`** - Hides the trajectory trail when aiming a bow.
- **`DisableReticleSpread`** - Stops the aiming reticle from spreading.
- **`DisableReticleSway`** - Stops the aiming reticle from swaying.
- **`DisableWeaponDegradation`** - Prevents weapons from wearing down over time.

## Visual
- **`DisableScreenSpaceShadows`** - Turns off directional screen-space shadow opacity live.
- **`DisableScreenSpaceReflections`** - Turns off screen-space reflections on water live.
- **`DisableVignette`** - Disables vignette from weather and timecycle modifiers.
- **`DisableBloom`** - Disables bloom from visual settings, weather, and timecycle modifiers.
- **`DisableFilmGrain`** - Disables film grain from weather and timecycle modifiers. Visual difference is minimal due to visual preservation.
- **`DisableCompositeDithering`** - Disables blue-noise dithering in the final composite. This may make color banding visible.
- **`DisableChromaticAberration`** - Disables color fringing from weather and timecycle modifiers.
- **`ReduceColorCorrection`** - Reduces weather and timecycle color correction. Fully adjustable.
___
- **`RemoveBlackBars`** - Removes black bars during cutscenes and cinematics.
- **`EnableDLSSAutoExposure`** - Enables automatic exposure with DLSS/DLAA to help reduce visual artifacts.
- **`FixFullscreenTabOut`** - Restores fullscreen mode after switching back to the game.
- **`MinimizeOnTabOut`** - Minimizes the game when you Alt+Tab away.
- **`DisableIdleCamera`** - Disables the cinematic idle camera.
- **`ReduceCameraShake`** - Reduces camera shake.
- **`ReduceCameraSway`** - Reduces camera sway.
- **`DisableHeadBob`** - Disables camera head bobbing while moving.
- **`CameraFOVOffset`** - Adjusts camera FOV beyond the normal limits. Positive values widen it, negative values narrow it. Range: `-3.0` to `3.0`, with `0.0` disabling the offset.

#### _World:_

- **`DisableInteriorLighting`** - Disables lighting effects inside buildings and other interiors.
- **`DisableDistantLights`** - Disables distant light sources. May cause bloom artifacts.

#### _Filters:_

- **`DisableDrunkFilter`** - Removes the visual effects shown when drunk.
- **`DisablePauseMenuFilter`** - Removes the visual effects shown when drunk.
- **`DisableEagleEyeFilter`** - Removes the screen filter used during Eagle Eye.
- **`DisableDeadEyeFilter`** - Removes the screen filter used during Dead Eye.
- **`DisablePauseMenuFilter`** - Removes the pause menu screen filter.
- **`DisableWeaponWheelFilter`** - Removes the screen filter used with the weapon wheel.
- **`DisableLowHealthFilter`** - Removes the visual effects shown at low health.

## Ambience

- **`DisableAmbientMusic`** - Disables music during free roam.
- **`DisableCombatMusic`** - Disables combat music.
- **`DisableWantedMusic`** - Disables music while wanted.

## Diagnostics 

- **`CrashDiagnostics`** - Optional crash detection logging. 

