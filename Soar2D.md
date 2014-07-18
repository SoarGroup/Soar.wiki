# Tank Soar and Eaters Configuration Files

Soar2D is a general framework that includes both Eaters and !TankSoar.  This document describes how to modify these environments using the configuration settings files.

<wiki:toc max_depth="2"/>

----

# Configuration Files

Soar2D configuration files are stored in the Soar2D folder. When running the soar2d jar, you may specify the configuration file to use on the command line, or run without specifying any and a dialog window will pop-up.

        java -jar soar2d.jar configs/tanksoar.cnf
        java -jar soar2d.jar configs/eaters.cnf
        java -jar soar2d.jar configs/room.cnf
        java -jar soar2d.jar

Configuration entries are of the format:

        ''key'' = ''value''; # Note the trailing semicolon.

Use the pound sign for comments. Start them anywhere on a line.

        # Comments go here

Configuration keys are simple identifiers. Stick to alphanumeric characters and underscores.

        exampleKey = ''value'';
        example_key = ''value'';

Configuration keys have an optional hierarchy separated by dots or braces. These are equivalent:

        path.to.key = ''value'';
        path.to.another = ''value'';
        
        path
        {
           to 
           {
              key = ''value'';
              another = ''value'';
           }
        }
        
        path
        {
           to 
           {
              key = ''value'';
           }
        }
        path.to.another = ''value'';

Configuration values are strings or an array of strings using the following notation:

        single = data;
        single_element_array = [ data ];
        trailing_comma_ok = [ data, ];
        two_element_array = [ data, banks ];
        two_element_array_with_trailer = [ data, banks, ];

Most whitespace is stripped out of the configuration file. These lines are all equivalent:

        path.to.key = databanks;        # Value is "databanks"
        path.to.key = data banks;       # Value is "databanks"
        path . to.key = databanks;      # Value is "databanks"
        path.t o.key = d a t a banks;   # Value is "databanks"
        pa th. to. k ey = "databanks";  # Value is "databanks"
        pa th. to. k ey 
        = "databanks";                  # Value is "databanks"

Preserve spaces using quotes:

        path.to.key = "data banks";     # Value is "data banks" with a space.
        arrays_too = [ "data banks", "another value" ]; # Values are "data banks" and "another value"

Don't split keys or values across lines:

        crazy.                 # Syntax error
        spacing = "databanks"; # 
        crazy.spacing = "data  # Value truncated
        banks";                # Syntax error

OK to split other things along lines (or not). These are all legal entires:

        key1 = value1;
        key2 = 
               value2;
        key3 = [ value3.1, value3.2, value3.3 ];
        key4
        =
        [ value4.1, value4.2 ];
        key5 = [
             value5.1,
             value5.2,
        ];
        key6 { subkey6.1 = value6.1; subkey6.2 = value6.2; }

Backslash doesn't escape anything (this is a change from the original behavior).

Code exists to easily pull out types boolean, string, int, double, or arrays of these types:

        parameter = 5.434; # config.requireDouble("parameter");
        switch = false;    # config.requireBoolean("switch");
        count = 4;         # config.requireInt("count");
        players = [7, 8]   # config.requireInts("players"); // returns int [] length 2

Defaults can be enforced in code:

        config.getInt("some.value.not.in.config.file", 4); // returns 4

## clients

Clients are encoded in a clients block using their names for their sub block. Additionally, their names must be enumerated in an active_clients array. For example:

        clients
        {
           active_clients = [ "watchdog", "timer" ];
           watchdog
           {
              command = "run-watchdog.bat";
           }
           timer
           {
              command = "run-timer.bat";
           }
           disabled # not enumerated, so it is ignored.
           {
              command = "run-something-someothertime.bat";
           }
        }

Note that there is a default, hidden client named "java-debugger". Don't use this name or put it in the active_clients list.

<table>
  <tr><td>**Path**</td><td>**Type**</td><td>**Values**</td><td>**Default**</td><td>**Comment**</td></tr>
  <tr><td>clients.active_clients</td><td>string array</td><td></td><td></td><td>Each active client. Clients not listed in this array but defined in this block are ignored.</td></tr>
  <tr><td>clients.''name''.command</td><td>string</td><td></td><td></td><td>Command to run from cwd</td></tr>
  <tr><td>clients.''name''.timeout</td><td>int</td><td></td><td>0</td><td>Seconds to wait for client to report in</td></tr>
  <tr><td>clients.''name''.after</td><td>boolean</td><td></td><td>true</td><td>true: spawn after all agents are created, false: spawn before all agents are created</td></tr>
</table>

## eaters

<table>
  <tr><td>**Path**</td><td>**Type**</td><td>**Values**</td><td>**Default**</td><td>**Comment**</td></tr>
  <tr><td>eaters.vision</td><td>int</td><td>number of cells</td><td>2</td><td>How far can the eater see?</td></tr>
  <tr><td>eaters.wall_penalty</td><td>int</td><td>points (negative)</td><td>-5</td><td>Penalty for running in to walls</td></tr>
  <tr><td>eaters.jump_penalty</td><td>int</td><td>points (negative)</td><td>-5</td><td>Penalty for executing a jump</td></tr>
  <tr><td>eaters.low_probability</td><td>double</td><td>probability</td><td>0.25</td><td>Used during random map generation</td></tr>
  <tr><td>eaters.high_probability</td><td>double</td><td>probability</td><td>0.75</td><td>Used during random map generation</td></tr>
</table>

## general

<table>
  <tr><td>Path</td><td>Type</td><td>Values</td><td>Default</td><td>Comment</td></tr>
  <tr><td>general.cycle_time_slice</td><td>double</td><td></td><td>50</td><td>How much simulation time passes per tick (ms)</td></tr>
  <tr><td>general.default_points</td><td>int</td><td></td><td>0</td><td>Starting points</td></tr>
  <tr><td>general.game</td><td>string</td><td>tanksoar, eaters, room, kitchen, taxi</td><td></td><td>What game</td></tr>
  <tr><td>general.map</td><td>string</td><td>path</td><td></td><td>Path to map file</td></tr>
  <tr><td>general.headless</td><td>boolean</td><td></td><td>false</td><td>Run headless</td></tr>
  <tr><td>general.preferences_file</td><td>string</td><td></td><td>"preferences"</td><td>Path to preferences file (used for common settings to preserve across runs such as last productions, window location).</td></tr>
  <tr><td>general.runs</td><td>int</td><td></td><td>1</td><td>How many back-to-back runs to execute</td></tr>
  <tr><td>general.seed</td><td>int</td><td></td><td>null (random default)</td><td>Seed Java and SML</td></tr>
  <tr><td>general.force_human</td><td>boolean</td><td></td><td>false</td><td>Force human input, overrides agent input. Great for debugging input link.</td></tr>
</table>

## soar

<table>
  <tr><td>**Path**</td><td>**Type**</td><td>**Values**</td><td>**Default**</td><td>**Comment**</td></tr>
  <tr><td>soar.max_memory_usage</td><td>int</td><td>bytes</td><td>kernel default</td><td>Call command max-memory-usage</td></tr>
  <tr><td>soar.port</td><td>int</td><td>valid TCP ports</td><td>12121</td><td>Connect/listen on this port</td></tr>
  <tr><td>soar.remote</td><td>string</td><td>IP address</td><td>null</td><td>Connect to a remote kernel at this IP</td></tr>
  <tr><td>soar.spawn_debuggers</td><td>boolean</td><td></td><td>true</td><td>Spawn debuggers on agent creation</td></tr>
  <tr><td>soar.soar_print</td><td>boolean</td><td></td><td>false</td><td>Log print events to file</td></tr>
</table>

## players

Players are encoded in a players block using arbitrary identifiers for their sub blocks. Active player IDs must be enumerated in an active_players array. For example, the following configuration file defines 3 players but only uses two of them for the run:

        players
        {
           active_players = [ "obscure", "simple" ];
           obscure
           {
              productions = "agents/tanksoar/obscure-bot.soar";
           }
           simple
           {
              productions = "agents/tanksoar/tutorial/simple-bot.soar";
           }
           mapping
           {
              productions = "agents/tanksoar/tutorial/mapping-bot.soar";
              shutdown_commands = [ "echo shutting down", "print" ];
           }
        }

* Do not id players with the prefix "gui" or "clone", the players created at runtime use those.

<table>
  <tr><td>**Path**</td><td>**Type**</td><td>**Values**</td><td>**Default**</td><td>**Comment**</td></tr>
  <tr><td>players.''id''.name</td><td>string</td><td></td><td>color</td><td>Agent name</td></tr>
  <tr><td>players.''id''.productions</td><td>string</td><td></td><td>null (human)</td><td>Productions</td></tr>
  <tr><td>players.''id''.script</td><td>string</td><td></td><td>null (human)</td><td>Do not use (yet), for testing</td></tr>
  <tr><td>players.''id''.color</td><td>string</td><td>red, blue, yellow, purple, orange, green, black</td><td>random</td><td>desired color</td></tr>
  <tr><td>players.''id''.pos</td><td>int array</td><td></td><td>random</td><td>Starting x,y coordinate (int array, length 2)</td></tr>
  <tr><td>players.''id''.facing</td><td>string</td><td>north, south, east, west</td><td>random</td><td>Starting facing direction, cardinal</td></tr>
  <tr><td>players.''id''.points</td><td>int</td><td></td><td>0</td><td>Starting points</td></tr>
  <tr><td>players.''id''.energy</td><td>int</td><td></td><td>game default</td><td>Starting energy (tanksoar)</td></tr>
  <tr><td>players.''id''.health</td><td>int</td><td></td><td>game default</td><td>Starting health (tanksoar)</td></tr>
  <tr><td>players.''id''.missiles</td><td>int</td><td></td><td>game default</td><td>Starting missiles (tanksoar)</td></tr>
  <tr><td>players.''id''.shutdown_commands</td><td>string array</td><td>valid Soar commands</td><td>null</td><td>Commands to run before destroying agent</td></tr>
</table>

## room

There are currently no configuration options for the Room environment.

## taxi

<table>
  <tr><td>**Path**</td><td>**Type**</td><td>**Values**</td><td>**Default**</td><td>**Comment**</td></tr>
  <tr><td>taxi.disable_fuel</td><td>boolean</td><td></td><td>false</td><td>If disabled, ignore effects of fuel</td></tr>
  <tr><td>taxi.fuel_starting_minimum</td><td>int</td><td></td><td>5</td><td>Fuel starts between this and maximum</td></tr>
  <tr><td>taxi.fuel_starting_maximum</td><td>int</td><td></td><td>12</td><td>Fuel starts between this and minimum</td></tr>
  <tr><td>taxi.fuel_maximum</td><td>int</td><td></td><td>14</td><td>Fuel goes to here when refueled</td></tr>
</table>

## tanksoar

<table>
  <tr><td>**Path**</td><td>**Type**</td><td>**Values**</td><td>**Default**</td><td>**Comment**</td></tr>
  <tr><td>tanksoar.max_missiles</td><td></td><td></td><td>15</td><td>Maximum missile count</td></tr>
  <tr><td>tanksoar.max_energy</td><td></td><td></td><td>1000</td><td>Maximum energy count</td></tr>
  <tr><td>tanksoar.max_health</td><td></td><td></td><td>1000</td><td>Maximum health count</td></tr>
  <tr><td>tanksoar.collision_penalty</td><td></td><td></td><td>-100</td><td>Penalty for colliding with another tank or wall</td></tr>
  <tr><td>tanksoar.max_missile_packs</td><td></td><td></td><td>3</td><td>Maximum number of missile packs to spawn at a time</td></tr>
  <tr><td>tanksoar.missile_pack_respawn_chance</td><td></td><td></td><td>5</td><td>Chance per turn that a missile pack spawns when below max</td></tr>
  <tr><td>tanksoar.shield_energy_usage</td><td></td><td></td><td>-20</td><td>Energy usage per turn that shields are on</td></tr>
  <tr><td>tanksoar.missile_hit_award</td><td></td><td></td><td>2</td><td>Points awarded when your missile connects with a tank</td></tr>
  <tr><td>tanksoar.missile_hit_penalty</td><td></td><td></td><td>-1</td><td>Points lost when hit by a missile</td></tr>
  <tr><td>tanksoar.frag_award</td><td></td><td></td><td>3</td><td>Points awarded when your missile frags a tank</td></tr>
  <tr><td>tanksoar.frag_penalty</td><td></td><td></td><td>-2</td><td>Points lost when fragged by a missile</td></tr>
  <tr><td>tanksoar.max_sound_distance</td><td></td><td></td><td>7</td><td>Maximum distance for the sound sensor</td></tr>
  <tr><td>tanksoar.missile_reset_threshold</td><td></td><td></td><td>100</td><td>Max amount of updates that can pass without a missile firing before resetting the map</td></tr>
</table>

## terminals

<table>
  <tr><td>**Path**</td><td>**Type**</td><td>**Values**</td><td>**Default**</td><td>**Comment**</td></tr>
  <tr><td>terminals.max_updates</td><td>int</td><td></td><td>0</td><td>World cycle count limit</td></tr>
  <tr><td>terminals.agent_command</td><td>boolean</td><td></td><td>false</td><td>Agent issues stop command (input-link, not stop-soar)</td></tr>
  <tr><td>terminals.points_remaining</td><td>boolean</td><td></td><td>false</td><td>No more points available on map</td></tr>
  <tr><td>terminals.winning_score</td><td>int</td><td></td><td>0</td><td>At least one agent has at least this many points</td></tr>
  <tr><td>terminals.food_remaining</td><td>boolean</td><td></td><td>false</td><td>There is no more food on the map (eaters)</td></tr>
  <tr><td>terminals.unopened_boxes</td><td>boolean</td><td></td><td>false</td><td>There are no unopened boxes on the map (eaters)</td></tr>
  <tr><td>terminals.fuel_remaining</td><td>boolean</td><td></td><td>false</td><td>Run out of fuel (taxi)</td></tr>
  <tr><td>terminals.passenger_delivered</td><td>boolean</td><td></td><td>false</td><td>Passenger successfully delivered (taxi)</td></tr>
  <tr><td>terminals.passenger_pick_up</td><td>boolean</td><td></td><td>false</td><td>Passenger removed from map (taxi)</td></tr>
</table>

# Logging

http://logging.apache.org/log4j/1.2/index.html

# Map Files

Maps are now stored in the config/maps/game folder where game is the game type, such as eaters.

## Map file

- objects_file (string)
- This file defines objects in the world, see Object File below. The path is relative to the map file.
- objects (string array)
- This is an array of objects ids that are available for use on the map. Often time these ids are one character so the map is easily human-readable.
- cells (block)
- This sub-block defines the cells in the map, or properties about the cells that will be randomly generated.
- cells.size (int)
- Width and height of map.
- cells.random_walls (boolean)
- Randomly generate the walls on this map.
- cells.random_food (boolean)
- Randomly place food on the map.
- cells.rows (block)
- Cell instances
- cells.rows.INTEGER (string array)
- The rows the map, from 0 to size - 1, represented as an array of strings. The strings maps to object ids. Separate multiple objects with dashes. Use a single dash for an empty cell.

## Objects File

Objects are under an objects sub-block, and then an id block where the name of the block is their id used in the human-readable map file. Objects need a name property, which is how they are referred to in the code and logs. The rest of the properties are mostly domain specific.

        # <ignored> means that the value is ignored, key presence is used for "true"
        #objects {
        #	+<id> {
        #		name = <name>;
        #		*<p1> = <value>;								# user property
        #		*<p1> = [<value1>, <value2>];					# user property
        #		?apply.points = <int>;							# number of points to apply
        #		?apply.energy = <int>;							# amount of energy to apply
        #		?apply.energy.shields = <boolean>;				# condition for energy apply
        #		?apply.health = <int>;							# amount of health to apply
        #		?apply.health.shields-down = <boolean>;			# condition for health apply
        #		?apply.missiles = <int>;						# number of missiles to apply
        #		?apply.remove = <boolean>;						# remove on apply
        #		?box-id = <int>;								# this box's id number (set after load)
        #		?apply.reward-info = <boolean>;					# contains reward information
        #		?apply.reward-info.positive-id = <int>;			# correct box id (set after load)
        #		?apply.reward = <boolean>;						# is reward box
        #		?apply.reward.correct = <boolean>;				# is the correct box (set randomly after load)
        #		?apply.reward.positive = <int>;					# reward if correct
        #		?apply.reward.negative = <int>;					# "reward" if incorrect, different from wrong box
        #		?apply.reset = <boolean>;						# reset sim on apply
        #		?apply.properties {								# these get moved to top level on applyProperties call
        #			?<p1> = <value>;							# user apply property
        #			?<p1> = [<value1>, <value2>];				# user apply property
        #		}
        #		?update.decay = <int>;							# decay apply.points by this amount on update
        #		?update.fly-missile = <int>;					# increment update.fly-missile phase on update
        #		?update.linger = <int>;							# decrement update.linger on update, remove at 0
        #	}
        #}
