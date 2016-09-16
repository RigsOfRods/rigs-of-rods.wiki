Since v0.4.7, RoR is internally driven by a set of global variables. These have certain defaults and can be set via config file (RoR.cfg), via command line switches or ingame console (work in progress). This system is inspired by Quake engine.

This wikipage is a draft for a http://docs.rigsofrods.org page.

<table>
<tr>
<th>Name</th><th>Type</th><th>Default</th><th>Conf. file</th><th>Meaning</th>
</tr>
<tr>
<td>app_state_active</td><td>AppState</td><td>BOOTSTRAP</td><td>~</td><td>Active game state</td>
</tr>
<tr>
<td>app_state_pending</td><td>AppState</td><td>NONE</td><td>~</td><td>Pending change of game state. Any value besides NONE causes immediate game state switch.</td>
</tr>
<tr><td>sim_terrain_active</td><td>string</td><td>(empty)</td><td>~</td><td>Current active terrain. Informative.</td></tr>
<tr><td>sim_terrain_pending</td><td>string</td><td>(empty)</td><td>Preselected Map</td><td>Next simulation map to be entered. Doesn't trigger immediate change.</td></tr>
<tr><td>sim_state_active</td><td>SimState</td><td>NONE</td><td>~</td><td>Current simulation state. Informative.</td></tr>
<tr><td>sim_state_pending</td><td>SimState</td><td>NONE</td><td>~</td><td>Pending sim. state change. Triggers immediate change.</td></tr>
<tr><td>NAME</td><td>TYPE</td><td>DEFAULT</td><td>CONFIGFILE</td><td>MEANING</td></tr>
<tr><td>NAME</td><td>TYPE</td><td>DEFAULT</td><td>CONFIGFILE</td><td>MEANING</td></tr>
</table>

<!--
<tr><td>NAME</td><td>TYPE</td><td>DEFAULT</td><td>CONFIGFILE</td><td>MEANING</td></tr>




// Multiplayer
static MpState          g_mp_state_active;       ///< Current state
static MpState          g_mp_state_pending;      ///< Requested state change
static std::string      g_mp_server_host;        // Replaces old SSETTING("Server name")     See 'Settings.h'
static int              g_mp_server_port;        // Replaces old ISETTING("Server port")     See 'Settings.h'
static std::string      g_mp_server_password;    // Replaces old SSETTING("Server password") See 'Settings.h'
static std::string      g_mp_player_name;        // Replaces old SSETTING("Nickname")        See 'Settings.h'

// Diagnostic
static bool             g_diag_trace_globals;

// System
static std::string      g_sys_process_dir;       ///< No ending slash.
static std::string      g_sys_user_dir;          ///< No ending slash.
static std::string      g_sys_config_dir;        ///< No ending slash. Replaces settings["Config Root"]
static std::string      g_sys_cache_dir;         ///< No ending slash. Replaces settings["Cache Path"] 
static std::string      g_sys_logs_dir;          ///< No ending slash. Replaces settings["Log Path"]
static std::string g_sys_resources_dir; ///< No ending slash. Replaces settings["Resources Path"]

-->