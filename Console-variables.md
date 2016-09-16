Since v0.4.7, RoR is internally driven by a set of global variables. These have certain defaults and can be set via config file (RoR.cfg), via command line switches or ingame console (work in progress). This system is inspired by Quake engine.

This wikipage is a draft for a http://docs.rigsofrods.org page.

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
<tr><td>sys_resources_dir</td><td>string</td><td>$sys_process_dir/resources</td><td>~</td><td>Builtin game resources.</td></tr>

<tr><th colspan="5">Diagnostic</th></tr>
<tr><td>diag_trace_globals</td><td>bool</td><td>true</td><td>~</td><td>Log variable updates to RoR.log?</td></tr>

</table>

More to come!

<!--
<tr><td>NAME</td><td>TYPE</td><td>DEFAULT</td><td>CONFIGFILE</td><td>MEANING</td></tr>
-->