Since v0.4.7, RoR is internally driven by a set of global variables. These have certain defaults and can be set via config file (RoR.cfg), via command line switches or ingame console (work in progress). This system is inspired by Quake engine.

This wikipage is a draft for a http://docs.rigsofrods.org page.

For meanings of AppState, MpState and SimState, see https://github.com/only-a-ptr/rigs-of-rods/blob/master/source/main/Application.h#L35-L61

<table>
<tr>
<th>Name</th><th>Type</th><th>Default</th><th>Conf. file</th><th>Description</th>
</tr>


<tr><th colspan="5">Application</th></tr>
<tr>
<td>app_state_active</td><td>AppState</td><td>BOOTSTRAP</td><td>~</td><td>Active game state</td>
</tr>
<tr>
<td>app_state_pending</td><td>AppState</td><td>NONE</td><td>~</td><td>Pending change of game state. Any value besides NONE causes immediate game state switch.</td>
</tr>


<tr><th colspan="5">Simulation</th></tr>
<tr><td>sim_terrain_active</td><td>string</td><td>(empty)</td><td>~</td><td>Current active terrain. Informative.</td></tr>
<tr><td>sim_terrain_pending</td><td>string</td><td>(empty)</td><td>Preselected Map</td><td>Next simulation map to be entered. Doesn't trigger immediate change.</td></tr>
<tr><td>sim_state_active</td><td>SimState</td><td>NONE</td><td>~</td><td>Current simulation state. Informative.</td></tr>
<tr><td>sim_state_pending</td><td>SimState</td><td>NONE</td><td>~</td><td>Pending sim. state change. Triggers immediate change.</td></tr>


<tr><th colspan="5">Multiplayer</th></tr>
<tr><td>mp_state_active</td><td>MpState</td><td>DISABLED</td><td>~</td><td>Active multiplayer state.</td></tr>
<tr><td>mp_state_pending</td><td>MpState</td><td>NONE</td><td>Network enable</td><td>Pending multiplayer state. Triggers immediate change.</td></tr>
<tr><td>mp_server_host</td><td>string</td><td>(empty)</td><td>Server name</td><td>Multiplayer server to join.</td></tr>
<tr><td>mp_server_port</td><td>int</td><td>0</td><td>Server port</td><td>Multiplayer server port.</td></tr>
<tr><td>mp_server_password</td><td>string</td><td>(empty)</td><td>Server password</td><td>Multiplayer server password.</td></tr>
<tr><td>mp_player_name</td><td>string</td><td>Anonymous</td><td>Nickname</td><td>Multiplayer nickname.</td></tr>


<tr><th colspan="5">System</th></tr>
<tr><td>sys_process_dir</td><td>string</td><td>(process path)</td><td>~</td><td>Directory where RoR is currently running.</td></tr>
<tr><td>sys_user_dir</td><td>string</td><td>(OS-dependent)</td><td>~</td><td>User directory. Windows: MyDocuments/Rigs of Rods [version]; Linux: ~/.rigsofrods; OSX: ~/.RigsOfRods</td></tr>
<tr><td>sys_config_dir</td><td>string</td><td>$sys_user_dir/config</td><td>~</td><td>Configuration files location.</td></tr>
<tr><td>sys_cache_dir</td><td>string</td><td>$sys_user_dir/cache</td><td>~</td><td>Mod cache read/write dir.</td></tr>
<tr><td>sys_logs_dir</td><td>string</td><td>$sys_user_dir/logs</td><td>~</td><td>Logs directory.</td></tr>
<tr><td>sys_resources_dir</td><td>string</td><td>$sys_process_dir /resources</td><td>~</td><td>Builtin game resources.
<tr><td>sys_screenshots_dir</td><td>string</td><td>$sys_user_dir /screenshots</td><td>~</td><td>Screenshots output directory.</td></tr>
<tr><td>sys_screenshots_format</td><td>string</td><td>jpg</td><td>Screenshot Format</td><td>Screenshot fileformat.</td></tr>


<tr><th colspan="5">Gfx</th></tr>
<tr><td>gfx_sight_range</td><td>float</td><td>5000</td><td>SightRange</td><td>Sight range of 3D scene.</td></tr>
<tr><td>gfx_mirrors_mode</td><td>int</td><td>0</td><td>Mirrors</td><td>Enable mirrors? 0=no, 1=yes</td></tr>
<tr><td>gfx_fov_external</td><td>float</td><td>60</td><td>FOV External</td><td>Field of view.</td></tr>
<tr><td>gfx_fov_internal</td><td>float</td><td>70</td><td>FOV Internal</td><td>Field of view.</td></tr>
<tr><td>gfx_envmap_mode</td><td>int</td><td>2</td><td>* Envmap<br>* EnvmapUpdateRate</td><td>Realtime vehicle reflection (environment map). 0=disabled; 1-6: update interleaving (1=update each frame, 2=update every 2n frame...)</td></tr>


<tr><th colspan="5">Diagnostic</th></tr>
<tr><td>diag_trace_globals</td><td>bool</td><td>true</td><td>~</td><td>Log variable updates to RoR.log?</td></tr>
<tr><td>diag_debug_envmap</td><td>bool</td><td>false</td><td>EnvMapDebug</td><td>Debug environment map?</td></tr>

</table>

More to come!

<!--
<tr><td>NAME</td><td>TYPE</td><td>DEFAULT</td><td>CONFIGFILE</td><td>MEANING</td></tr>
-->

# Raw status notes
```
ROR.CFG - STATUS
================

-- ?? --
Configurator Size=500, 600
GearboxMode=Automatic shift
Lights=All vehicles, main lights
Mirrors=Yes

-- DEAD ---
Shadow optimizations=Yes
Advanced Logging=No
Allow NVPerfHUD=No
Beam Break Debug=No
Beam Deform Debug=No
Colour Depth
DOF=No
DOFDebug=No
DevMode=No       ----------- REMOVE
DisableCollisions              
DisableSelfCollisions=No
Enable Ingame Console=No
Enforce Log Path=
Floating-point mode=Fastest
Motion blur=No
NoCrashRpt=No
Trigger Debug=No
dirsep=\      ---------------- ELIMINATE!!!!

------------ TODO ----------------


-- GFX
STR   Sky effects         ;; gfx_sky_effects
STR   Water effects=      ;; gfx_water_mode
FLOAT FOV External=60     ;; gfx_fov_external
FLOAT FOV Internal=75     ;; gfx_fov_internal
FLOAT FPS-Limiter=200     ;; gfx_fps_limit
VideoCameraDebug=No       ;; diag_videocameras

-- MP
User Token                ;; mp_user_token
GUID=1ada7909-b929-4240-b7b5-39cd082755f8 ;; mp_guid

-- SIM
"Replay mode"        ;; sim_replay_enabled
"Replay length"      ;; sim_replay_length
"Replay Steps per second" ;; sim_replay_stepping
Position Storage=No  ;; sim_position_storage
Preselected Truck    ;; sim_next_vehicle



-------------- DONE ---------------

Force Feedback=Yes          ;; input_forcefback_enable
Force Feedback Camera=0                        _camera
Force Feedback Centering=50                    _centering
Force Feedback Gain=100                        _gain
Force Feedback Stress=100                      _stress


BOOL  Waves=No            ;; gfx_water_waves
BOOL  disableOverViewMap  ;; gfx_minimap_mode
BOOL  Particles=Yes       ;; gfx_particles_mode
BOOL  Glow=No             ;; gfx_enable_glow
BOOL  HDR=No              ;; gfx_enable_hdr
BOOL  HeatHaze=No         ;; gfx_enable_heathaze
BOOL  Envmap=Yes          ;; gfx_envmap_mode
STR   External Camera Mode;; gfx_extcam_mode
BOOL  Sunburn=No          ;; gfx_enable_sunburn
STR   Texture Filtering=  ;; gfx_texture_filter
STR   Vegetation=         ;; gfx_vegetation_mode
STR   Shadow technique=   ;; gfx_shadow_mode
FLOAT SightRange=5000     ;; gfx_sight_range
BOOL  Skidmarks           ;; gfx_skidmarks_mode

-- DIAG
RigImporter_Debug_TraverseAndLogAllNodes=No ;; diag_rig_log_node_import
RigImporter_PrintNodeStatsToLog=No          ;; diag_rig_log_node_stats
RigImporter_PrintMessagesToLog=No           ;; diag_rig_log_messages
Debug Collisions=No ;; diag_collisions
Debug Truck Mass=No ;; diag_truck_mass
EnvMapDebug=No      ;; diag_envmap


-- INPUT
Input Grab=All     ;; input_grab_mode
ArcadeControls=Yes ;; input_use_arcade

-- APP
Language=Czech       ;; app_language
Language Short=cs_CZ ;; app_locale
Multi-threading=Yes  ;; app_multithread

-- SYS
Profiler output dir= ;; sys_profiler_dir
~~TODO~~             ;; sys_screenshot_dir
Screenshot Format    ;; sys_screenshot_format

-- AUDIO
Sound Volume              ;; audio_master_volume
Creak Sound=No            ;; audio_enable_creak
AudioDevice= °STR°        ;; audio_device_name
MainMenuMusic             ;; audio_menu_music

```