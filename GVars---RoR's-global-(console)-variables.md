Since v0.4.7, RoR is internally driven by a set of global variables. These have certain defaults and can be set via config file (RoR.cfg), via command line switches or ingame console (work in progress). This system is inspired by Quake engine: http://www.quakeforge.net/doxygen/cvars.html

This wikipage is a draft for a http://docs.rigsofrods.org page.

For meanings of AppState, MpState and SimState, see https://github.com/only-a-ptr/rigs-of-rods/blob/master/source/main/Application.h#L35-L61

Roles:
* **live**  - Change has immediate effect
* **trig.** - Trigger; change has immediate effect
* **next**  - Affects next user action
* **boot**  - Only effective after game restart
* **info**  - Changing has no effect (but may de-stabilize the game).

<table>

<tr><th>Name                   <th>Type (role)       <th>Default      <th>Conf. file         <th>Description


<tr><th colspan="5">Application</th>

<tr><td>app_state_active       <td>AppState (info)   <td>BOOTSTRAP    <td>~                  <td>Active game state
<tr><td>app_state_pending      <td>AppState (trig.)  <td>NONE         <td>~                  <td>New game state trigger
<tr><td>app_language           <td>string (boot)     <td>English      <td>Language           <td>
<tr><td>app_locale             <td>string (boot)     <td>en_EN        <td>Language Short     <td>
<tr><td>app_multithread        <td>bool (next)       <td>true         <td>Multi-threading    <td>
<tr><td>sys_screenshot_format  <td>string (next)     <td>jpg          <td>Screenshot Format  <td>Fileformat


<tr><th colspan="5">Simulation</th>

<tr><td>sim_active_terrain     <td>string (info)     <td>(empty)      <td>~                  <td>Current terrain
<tr><td>sim_next_terrain       <td>string (next)     <td>(empty)      <td>Preselected Map    <td>Terrain to use next
<tr><td>sim_state_active       <td>SimState (info)   <td>NONE         <td>~                  <td>Current simulation state
<tr><td>sim_state_pending      <td>SimState (trig.)  <td>NONE         <td>~                  <td>New sim state trigger


<tr><th colspan="5">Multiplayer</th>

<tr><td>mp_state_active        <td>MpState (info)    <td>DISABLED     <td>~                  <td>Active multiplayer state
<tr><td>mp_state_pending       <td>MpState (trig.)   <td>NONE         <td>Network enable     <td>Next mp state trigger
<tr><td>mp_server_host         <td>string (next)     <td>(empty)      <td>Server name        <td>MP server to join
<tr><td>mp_server_port         <td>int (next)        <td>0            <td>Server port        <td>MP server port
<tr><td>mp_server_password     <td>string (next)     <td>(empty)      <td>Server password    <td>MP server password
<tr><td>mp_player_name         <td>string (live)     <td>Anonymous    <td>Nickname           <td>MP player nickname./td>


<tr><th colspan="5">System</th>


<tr><td>sys_process_dir        <td>string (boot)     <td>(detect)              <td>~                   <td>Directory where RoR is currently running.
<tr><td>sys_user_dir           <td>string (boot)     <td>(detect)              <td>~                   <td>User directory. Windows: MyDocuments/Rigs of Rods [version]; Linux: ~/.rigsofrods; OSX: ~/.RigsOfRods
<tr><td>sys_config_dir         <td>string (live)     <td>$user/config          <td>~                   <td>Configuration files location.
<tr><td>sys_cache_dir          <td>string (live)     <td>$user/cache           <td>~                   <td>Mod cache read/write dir.
<tr><td>sys_logs_dir           <td>string (live)     <td>$user/logs            <td>~                   <td>Logs directory.
<tr><td>sys_profiler_dir       <td>string (live)     <td>$user /profiler       <td>Profiler output dir <td>Logs directory.
<tr><td>sys_resources_dir      <td>string (boot)     <td>$workdir /resources   <td>~                   <td>Builtin game resources
<tr><td>sys_screenshot_dir     <td>string (live)     <td>$user /screenshots    <td>~                   <td>Screenshots output directory



<tr><th colspan="5">Gfx</th>

<tr><td>gfx_sight_range        <td>float (live)      <td>5000         <td>SightRange                <td>Sight range of 3D scene.
<tr><td>gfx_mirrors_mode       <td>int (live)        <td>0            <td>Mirrors                   <td>Enable mirrors? 0=no, 1=yes
<tr><td>gfx_fov_external       <td>float (live)      <td>60           <td>FOV External              <td>Field of view.
<tr><td>gfx_fov_internal       <td>float (live)      <td>70           <td>FOV Internal              <td>Field of view.
<tr><td>gfx_envmap_mode        <td>int (live)        <td>2            <td>Envmap + EnvmapUpdateRate <td>Realtime vehicle reflection (environment map). 0=disabled; 1-6: update interleaving (1=update each frame, 2=update every 2n frame...)
<tr><td>gfx_water_waves        <td>bool (boot)       <td>true         <td>Waves                     <td>Hydrax
<tr><td>gfx_minimap_mode       <td>int (boot)        <td>1            <td>disableOverViewMap        <td>
<tr><td>gfx_particles_mode     <td>int (next)        <td>1            <td>Particles                 <td>Use particles?
<tr><td>gfx_enable_glow        <td>bool (boot)       <td>false        <td>Glow                      <td>Use 'Glow' effect?
<tr><td>gfx_enable_videocams   <td>bool (next)       <td>true         <td>gfx_enable_videocams      <td>Enable VidCams bz default?
<tr><td>gfx_enable_hdr         <td>bool (boot)       <td>false        <td>HDR                       <td>Use High-Dynamic-Range (HDR)?
<tr><td>gfx_enable_heathaze    <td>bool (boot)       <td>false        <td>HeatHaze                  <td>Use heat haze effect?
<tr><td>gfx_extcam_mode        <td>int (live)        <td>1            <td>External Camera Mode      <td>
<tr><td>gfx_enable_sunburn     <td>bool (boot)       <td>false        <td>Sunburn                   <td>Use 'sunburn' effect?
<tr><td>gfx_texture_filter     <td>int (boot)        <td>(trilinear)  <td>Texture Filtering         <td>
<tr><td>gfx_vegetation_mode    <td>int (next)        <td>(full)       <td>Vegetation                <td>
<tr><td>gfx_shadow_mode        <td>int (boot)        <td>(PSSM)       <td>Shadow technique          <td>
<tr><td>gfx_sight_range        <td>float (live)      <td>5000.0       <td>SightRange                <td>
<tr><td>gfx_skidmarks_mode     <td>int (next)        <td>1            <td>Skidmarks                 <td>
<tr><td>gfx_flares_mode        <td>int (next)        <td>3            <td>Lights                    <td>Flares and lights. Takes effect on vehicle (re)spawn.


<tr><th colspan="5">Input/Output</th>

<tr><td>io_input_grab_mode       <td>int (boot)        <td>1            <td>Input Grab                <td>Input grabbing mode
<tr><td>io_arcade_controls       <td>bool (next)       <td>false        <td>ArcadeControls            <td>
<tr><td>io_ff_enabled            <td>bool (next)       <td>false        <td>Force Feedback            <td>Force feedback enabled?
<tr><td>io_ff_camera_gain        <td>float (live)      <td>             <td>Force Feedback Camera     <td>Force feedback camera gain
<tr><td>io_ff_center_gain        <td>float (live)      <td>0.5          <td>Force Feedback Centering  <td>Force feedback center gain
<tr><td>io_ff_master_gain        <td>float (live)      <td>1.0          <td>Force Feedback Gain       <td>Force feedback master gain
<tr><td>io_ff_stress_gain        <td>float (live)      <td>1.0          <td>Force Feedback Stress     <td>Force feedback stress gain  
<tr><td>io_outgauge_mode         <td>int (boot)        <td>0            <td>OutGauge Mode             <td>1=enabled
<tr><td>io_outgauge_ip           <td>string (boot)     <td>192.168.1.100<td>OutGauge IP               <td>
<tr><td>io_outgauge_port         <td>int (boot)        <td>1337         <td>OutGauge Port             <td>
<tr><td>io_outgauge_delay        <td>float (boot)      <td>10.0         <td>OutGauge Delay            <td>
<tr><td>io_outgauge_id           <td>int (boot)        <td>0            <td>OutGauge ID               <td> 


<tr><th colspan="5">Audio</th>

<tr><td>audio_master_volume    <td>float (live)      <td>1.0          <td>Sound Volume       <td>
<tr><td>audio_enable_creak     <td>bool (boot)       <td>false        <td>Creak Sound        <td>Beams creaking when deformed?
<tr><td>audio_device_name      <td>string (boot)     <td>(detect)     <td>AudioDevice        <td>
<tr><td>audio_menu_music       <td>bool (next)       <td>true         <td>MainMenuMusic      <td>Play music in main menu?
  

<tr><th colspan="5">Diagnostic</th>

<tr><td>diag_trace_globals        <td>bool (live)    <td>true         <td>~                  <td>Log variable updates to RoR.log?
<tr><td>diag_debug_envmap         <td>bool (next)    <td>false        <td>EnvMapDebug        <td>Debug environment map?
<tr><td>diag_collisions           <td>bool (boot)    <td>false        <td>Debug Collisions   <td>
<tr><td>diag_truck_mass           <td>bool (live)    <td>false        <td>Debug Truck Mass   <td>
<tr><td>diag_envmap               <td>bool (next)    <td>false        <td>EnvMapDebug        <td>
<tr><td>diag_videocameras         <td>bool (next)    <td>false        <td>VideoCameraDebug   <td>
<tr><td>diag_rig_log_node_import  <td>bool (next)    <td>false        <td>RigImporter ._Debug ._TraverseAndLog .AllNodes <td>
<tr><td>diag_rig_log_node_stats   <td>bool (next)    <td>false        <td>RigImporter ._PrintNodeStatsToLog           <td>
<tr><td>diag_rig_log_messages     <td>bool (next)    <td>false        <td>RigImporter ._PrintMessagesToLog            <td>

</table>

More to come!

<!--
<tr><td>VARNAME       <td>DATATYPE (EFFECT)       <td>DEFAULT         <td>CONFIG      <td>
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


-- MP
User Token                ;; mp_user_token
GUID=1ada7909-b929-4240-b7b5-39cd082755f8 ;; mp_guid

-------------- DONE ---------------

```