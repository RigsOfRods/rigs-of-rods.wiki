Since v0.4.7, RoR is internally driven by a set of global variables. These have certain defaults and can be set via config file (RoR.cfg), via command line switches or ingame console (work in progress). This system is inspired by Quake engine.

This wikipage is a draft for a http://docs.rigsofrods.org page.

For meanings of AppState, MpState and SimState, see https://github.com/only-a-ptr/rigs-of-rods/blob/master/source/main/Application.h#L35-L61

<table>

<tr><th>Name</th>                   <th>Type (role)</th>         <th>Default</th>      <th>Conf. file</th>       <th>Description</th>


<tr><th colspan="5">Application</th>

<tr><td>app_state_active       <td>AppState (info)     <td>BOOTSTRAP    <td>~                <td>Active game state
<tr><td>app_state_pending      <td>AppState (trig.)    <td>NONE         <td>~                <td>New game state trigger


<tr><th colspan="5">Simulation</th>

<tr><td>sim_active_terrain     <td>string (info)     <td>(empty)      <td>~                <td>Current terrain
<tr><td>sim_next_terrain       <td>string (next)     <td>(empty)      <td>Preselected Map  <td>Terrain to use next
<tr><td>sim_state_active       <td>SimState (info)   <td>NONE         <td>~                <td>Current simulation state
<tr><td>sim_state_pending      <td>SimState (trig.)  <td>NONE         <td>~                <td>New sim state trigger


<tr><th colspan="5">Multiplayer</th>

<tr><td>mp_state_active        <td>MpState (info)    <td>DISABLED     <td>~                <td>Active multiplayer state
<tr><td>mp_state_pending       <td>MpState (trig.)   <td>NONE         <td>Network enable   <td>Next mp state trigger
<tr><td>mp_server_host         <td>string (next)     <td>(empty)      <td>Server name      <td>MP server to join
<tr><td>mp_server_port         <td>int (next)        <td>0            <td>Server port      <td>MP server port
<tr><td>mp_server_password     <td>string (next)     <td>(empty)      <td>Server password  <td>MP server password
<tr><td>mp_player_name         <td>string (hot)      <td>Anonymous    <td>Nickname         <td>MP player nickname./td>


<tr><th colspan="5">System</th>


<tr><td>sys_process_dir        <td>string (boot)     <td>(detect)     <td>~                <td>Directory where RoR is currently running.
<tr><td>sys_user_dir           <td>string (boot)     <td>(detect)     <td>~                <td>User directory. Windows: MyDocuments/Rigs of Rods [version]; Linux: ~/.rigsofrods; OSX: ~/.RigsOfRods
<tr><td>sys_config_dir         <td>string (hot)      <td>$user/config <td>~                <td>Configuration files location.
<tr><td>sys_cache_dir          <td>string (hot)      <td>$user/cache  <td>~                <td>Mod cache read/write dir.
<tr><td>sys_logs_dir           <td>string (hot)      <td>$user/logs   <td>~                <td>Logs directory.
<tr><td>sys_resources_dir      <td>string (boot)     <td>$workdir /resources   <td>~       <td>Builtin game resources
<tr><td>sys_screenshots_dir    <td>string (hot)      <td>$user /screenshots    <td>~       <td>Screenshots output directory
<tr><td>sys_screenshots_format <td>string (next)     <td>jpg          <td>Screenshot Format <td>Screenshot fileformat


<tr><th colspan="5">Gfx</th>

<tr><td>gfx_sight_range        <td>float (hot)       <td>5000         <td>SightRange       <td>Sight range of 3D scene.
<tr><td>gfx_mirrors_mode       <td>int (hot)         <td>0            <td>Mirrors          <td>Enable mirrors? 0=no, 1=yes
<tr><td>gfx_fov_external       <td>float (hot)       <td>60           <td>FOV External     <td>Field of view.
<tr><td>gfx_fov_internal       <td>float (hot)       <td>70           <td>FOV Internal     <td>Field of view.
<tr><td>gfx_envmap_mode        <td>int (hot)         <td>2            <td>Envmap + EnvmapUpdateRate <td>Realtime vehicle reflection (environment map). 0=disabled; 1-6: update interleaving (1=update each frame, 2=update every 2n frame...)


<tr><th colspan="5">Diagnostic</th>

<tr><td>diag_trace_globals     <td>bool (hot)        <td>true         <td>~                <td>Log variable updates to RoR.log?
<tr><td>diag_debug_envmap      <td>bool (next)       <td>false        <td>EnvMapDebug      <td>Debug environment map?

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

-------------- DONE ---------------

--- GFX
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
Force Feedback=Yes          ;; input_forcefback_enable
Force Feedback Camera=0                        _camera
Force Feedback Centering=50                    _centering
Force Feedback Gain=100                        _gain
Force Feedback Stress=100                      _stress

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