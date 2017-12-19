
Since v0.4.7, RoR is internally driven by a set of global variables. These have certain defaults and can be set via config file (RoR.cfg), via command line switches or ingame console (work in progress). This system is inspired by Quake engine: http://www.quakeforge.net/doxygen/cvars.html

This wikipage is a draft for a http://docs.rigsofrods.org page.

The names and values refer to future release v0.4.8, see this PR which contains signifficant refactor of GVars: https://github.com/RigsOfRods/rigs-of-rods/pull/1333

For meanings of AppState, MpState and SimState, see https://github.com/only-a-ptr/rigs-of-rods/blob/master/source/main/Application.h#L35-L61

Info on GVars:
* Active state - current effective value
* Pending state - if different from Active, signals a request for change at a certain moment - see 'roles' below.
* Name - the console name (lower_case), for example 'app_screenshot_format'
* Config name - the legacy name printed to RoR.cfg by RoRConfig utility, for example 'Screenshot Format'. Not all GVars are present in config file.

Roles:
* **live**  - Change has immediate effect
* **trig.** - Trigger; change has immediate effect
* **next**  - Affects next user action
* **boot**  - Only effective after game restart

<table>

<tr><th>Name (Conf. name)      <th>Type (role)       <th>Description


<tr><th colspan="3">Application</th>

<tr><td>app_state                                         <td>AppState (trig.)         <td>Game state trigger. Default active: BOOTSTRAP, default pending: MAIN_MENU
<tr><td>app_language<br>(Language)                        <td>string (boot)            <td>Language, default: English
<tr><td>app_locale<br>(Language Short)                    <td>string (boot)            <td>Locale, default: en_EN
<tr><td>app_multithread<br>(Multi-threading)              <td>bool (next)              <td>Enable multithreading? Default: true
<tr><td>app_screenshot_format<br>(Screenshot Format)      <td>string (next)            <td>Fileformat; default: jpg

<tr><th colspan="3">Simulation</th>

<tr><td>sim_terrain_name<br>(Preselected Map)             <td>string (next)            <td>Terrain to use next
<tr><td>sim_state                                         <td>SimState (trig.)         <td>Simulation state trigger; default: NONE
<tr><td>sim_replay_enabled   <br>(Replay mode)              <td>bool (next)             <td>Default: false             
<tr><td>sim_replay_length    <br>(Replay length)            <td>int (next)              <td>Default: 200                
<tr><td>sim_replay_stepping  <br>(Replay Steps per second)  <td>int (next)              <td>Default: 1000               
<tr><td>sim_position_storage <br>(Position Storage)         <td>bool (next)             <td>Default: false              
<tr><td>sim_gearbox_mode     <br>(GearboxMode)              <td>SimGearboxMode          <td>Default: AUTO


<tr><th colspan="3">Multiplayer</th>

<tr><td>mp_state_active     <br>(Network enable )         <td>MpState (trig.)           <td>Multiplayer state trigger; Default: DISABLED
<tr><td>mp_server_host     <br>(Server name    )         <td>string (next)              <td>MP server to join
<tr><td>mp_server_port     <br>(Server port    )         <td>int (next)                 <td>MP server port
<tr><td>mp_server_password <br>(Server password)         <td>string (next)              <td>MP server password
<tr><td>mp_player_name     <br>(Nickname       )         <td>string (live)              <td>MP player nickname; default: Player/td>
<tr><td>mp_portal_url      <br>(MP portal URL)           <td>string (live)              <td>Default: http://multiplayer.rigsofrods.org


<tr><th colspan="3">System</th>


<tr><td>sys_process_dir                                 <td>string (boot)               <td>Directory where RoR is currently running. Detected.
<tr><td>sys_user_dir                                    <td>string (boot)               <td>User directory, detected. Windows: MyDocuments/Rigs of Rods [version]; Linux: ~/.rigsofrods; OSX: ~/.RigsOfRods.
<tr><td>sys_config_dir                                  <td>string (live)               <td>Configuration files location. Default: $user/config       
<tr><td>sys_cache_dir                                   <td>string (live)               <td>Mod cache read/write dir.     Default: $user/cache        
<tr><td>sys_logs_dir                                    <td>string (live)               <td>Logs directory.               Default: $user/logs         
<tr><td>sys_profiler_dir<br>(Profiler output dir)       <td>string (live)               <td>For developers.               Default: $user /profiler    
<tr><td>sys_resources_dir                               <td>string (boot)               <td>Builtin game resources        Default: $workdir /resources
<tr><td>sys_screenshot_dir                              <td>string (live)               <td>Screenshots output directory  Default: $user /screenshots 



<tr><th colspan="3">Gfx</th>

 <tr><td>gfx_flares_mode      <br>(Lights)                  <td>GfxFlaresMode (next)  <td>Flares and lights. Takes effect on vehicle (re)spawn.    Default: GfxFlaresMode::"all vehicles, headlights"
 <tr><td>gfx_shadow_type      <br>(Shadow technique)        <td>GfxShadowType (boot)  <td>Default: GfxShadowType::NONE     
 <tr><td>gfx_extcam_mode      <br>(External Camera Mode)    <td>GfxExtCamMode (live)  <td>Default: GfxExtCamMode::PITCHING 
 <tr><td>gfx_sky_mode         <br>(Sky effects)             <td>GfxSkyMode    <td>Default: GfxSkyMode::SANDSTORM   
 <tr><td>gfx_texture_filter   <br>(Texture Filtering)       <td>GfxTexFilter  (boot)  <td>Default: GfxTexFilter::TRILINEAR 
 <tr><td>gfx_vegetation_mode  <br>(Vegetation)              <td>GfxVegetation   <td>Default: GfxVegetation::NONE     
 <tr><td>gfx_water_mode       <br>(Water effects)           <td>GfxWaterMode    <td>Default: GfxWaterMode::BASIC     
  <tr><td>gfx_enable_sunburn   <br>(Sunburn)                <td>bool  (boot)           <td>Use 'sunburn' effect? Default: false
  <tr><td>gfx_water_waves      <br>(Waves)                  <td>bool (boot)            <td>Enable Hydrax? Default: false
  <tr><td>gfx_minimap_disabled <br>(disableOverViewMap)     <td>bool             <td>Default: false
  <tr><td>gfx_particles_mode   <br>(Particles)              <td>int   (next)           <td>Use particles?  Default: 0
  <tr><td>gfx_enable_glow      <br>(Glow)                   <td>bool  (boot)           <td>Use 'Glow' effect? Default: false                   
  <tr><td>gfx_enable_hdr       <br>(HDR)                    <td>bool  (boot)           <td>Use High-Dynamic-Range (HDR)? Default: false     
  <tr><td>gfx_enable_dof       <br>(DOF)                    <td>bool  (boot)           <td>Use Depth-of-Field (DOF)? Default: false                
  <tr><td>gfx_enable_heathaze  <br>(HeatHaze)               <td>bool  (boot)           <td>Use heat haze effect? Default: false                   
  <tr><td>gfx_enable_videocams <br>(gfx_enable_videocams)   <td>bool             <td>Enable VidCams by default? Default: false                   
  <tr><td>gfx_envmap_enabled   <br>(Envmap)                 <td>bool             <td>Realtime vehicle reflection (environment map). Default: false                   
  <tr><td>gfx_envmap_rate      <br>(EnvmapUpdateRate)       <td>int               <td>Realtime vehicle reflection (environment map). 1-6: update interleaving (1=update each frame, 2=update every 2n frame...) . Default: 2
  <tr><td>gfx_skidmarks_mode   <br>(Skidmarks)              <td>int              <td>Default: 0
  <tr><td>gfx_sight_range      <br>(SightRange)             <td>float  (live)           <td>Sight range of 3D scene. Default: 3000.f
  <tr><td>gfx_fov_external     <br>(FOV External)           <td>float (live)            <td>Field of view. Default: 60.f
  <tr><td>gfx_fov_internal     <br>(FOV Internal)           <td>float  (live)           <td>Field of view. Default: 75.f
  <tr><td>gfx_fps_limit        <br>(FPS-Limiter)            <td>int              <td>Default: 0
  <tr><td>gfx_speedo_digital        <br>(DigitalSpeedo)     <td>bool (next)              <td>Controls on-screen dashboard looks. Default: false
  <tr><td>gfx_speedo_imperial                               <td>bool (next)              <td>Controls on-screen dashboard looks. Default: 0
  <tr><td>gfx_motion_blur <br>(Motion blur)                 <td>bool (next)              <td>Motion blur effect, default: disabled

<tr><th colspan="3">Input/Output</th>

<tr><td>io_input_grab_mode<br>(Input Grab              )       <td>int (boot)        <td>Input grabbing mode        Default: 1            
<tr><td>io_arcade_controls<br>(ArcadeControls          )       <td>bool (next)       <td>                           Default: false        
<tr><td>io_ff_enabled     <br>(Force Feedback          )       <td>bool (next)       <td>Force feedback enabled?    Default: false        
<tr><td>io_ff_camera_gain <br>(Force Feedback Camera   )       <td>float (live)      <td>Force feedback camera gain       
<tr><td>io_ff_center_gain <br>(Force Feedback Centering)       <td>float (live)      <td>Force feedback center gain Default: 0.5          
<tr><td>io_ff_master_gain <br>(Force Feedback Gain     )       <td>float (live)      <td>Force feedback master gain Default: 1.0          
<tr><td>io_ff_stress_gain <br>(Force Feedback Stress   )       <td>float (live)      <td>Force feedback stress gain Default: 1.0           
<tr><td>io_outgauge_mode  <br>(OutGauge Mode           )       <td>int (boot)        <td>1=enabled                  Default: 0            
<tr><td>io_outgauge_ip    <br>(OutGauge IP             )       <td>string (boot)     <td>                           Default: 192.168.1.100
<tr><td>io_outgauge_port  <br>(OutGauge Port           )       <td>int (boot)        <td>                           Default: 1337         
<tr><td>io_outgauge_delay <br>(OutGauge Delay          )       <td>float (boot)      <td>                           Default: 10.0         
<tr><td>io_outgauge_id    <br>(OutGauge ID             )       <td>int (boot)        <td>                           Default: 0

<tr><th colspan="3">Audio</th>

<tr><td>audio_master_volume<br>(Sound Volume )               <td>float (live)         <td>                               Default: 1.0
<tr><td>audio_enable_creak <br>(Creak Sound  )               <td>bool (boot)          <td>Beams creaking when deformed?  Default: false
<tr><td>audio_device_name  <br>(AudioDevice  )               <td>string (boot)        <td>                               Default: (detect)
<tr><td>audio_menu_music   <br>(MainMenuMusic)               <td>bool (next)          <td>Play music in main menu?       Default: true

<tr><th colspan="3">Diagnostic</th>

<tr><td>diag_trace_globals                                                            <td>bool (live)    <td>Log variable updates to RoR.log? Default:true
<tr><td>diag_debug_envmap       <br>(EnvMapDebug     )                                <td>bool (next)    <td>Debug environment map? default:false
<tr><td>diag_collisions         <br>(Debug Collisions)                                <td>bool (boot)    <td>Default: false
<tr><td>diag_truck_mass         <br>(Debug Truck Mass)                                <td>bool (live)    <td>Default: false
<tr><td>diag_envmap             <br>(EnvMapDebug     )                                <td>bool (next)    <td>Default: false
<tr><td>diag_videocameras       <br>(VideoCameraDebug)                                <td>bool (next)    <td>Default: false
<tr><td>diag_rig_log_node_import <br>(RigImporter_Debug ._TraverseAndLogAllNodes)     <td>bool (next)    <td>Default: false
<tr><td>diag_rig_log_node_stats  <br>(RigImporter_PrintNodeStatsToLog)                <td>bool (next)    <td>Default: false
<tr><td>diag_rig_log_messages    <br>(RigImporter_PrintMessagesToLog)                 <td>bool (next)    <td>Default: false
<tr><td>diag_extra_resource_dir  <br>(resourceIncludePath)                            <td>string (next)  <td>Extra media directory, evaluated each time an actor is spawned. Command line option: "-includepath". Empty by default.

</table>

More to come!

Retired RoR.cfg entries:
* "Mirrors" - unused since old 'special prop mirrors' were [unified](https://github.com/RigsOfRods/rigs-of-rods/pull/1271) with VideoCameras
* "Advanced Logging" (Enables fancy HTML logs for loaded terrains, objects and trucks) - Dead since v0.4.5
* "SpeedUnit" (values: Metric/Imperial, sets appearence of on-screen dashboard) - will be converted to `<bool> gfx_speedo_imperial`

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
