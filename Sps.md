#summary Splinter Soar project notes (sps)
#labels Phase-Support

Note: This help refers to the trunk and future releases, and is not included with the latest round of Soar releases (9.0.1, 9.1.1, 9.2.0).

# Introduction

Splinter Soar (sps) is included in the soar-java/soar-sps folder of the Soar suite.


# I/O

# = Input link specification

input-link
- time (id) wall clock time that soar has been running
- seconds (int) seconds
- microseconds (int) [microsecond fraction of current second
- self
- name (string) agent name
- pose
- x (float) current x in meters
- y (float) current y in meters
- z (float) [0](0..1000000]) current z in meters
- yaw (float or int) [- x-velocity (float) meters per second
- y-velocity (float) meters per second
- yaw-velocity (float) degrees per second
- waypoints
- waypoint (id) one of these for each registered, enabled waypoint
- id (string) user-defined identifier string
- x (float) x position in meters
- y (float) y position in meters
- z (float) [0](-180..180]) z position in meters
- distance (float) [distance to waypoint in meters
- yaw (float or int) what yaw to turn to to face the waypoint
- relative-bearing (float or int) if positive then turn left
- abs-relative-bearing (float or int) [0..](0..]) absolute value of relative bearing
- received-messages
- message (id) one of these for each received event
- from (string) [source of message
- first (id) starts linked list
- word (string)
- next (id or sting "nil" to end)
- word (string)
- next (id or string "nil" to end) ... etc.
- ranges
- range (id) one per range slice
- start (float or int) [-180..180](http]) starting degree that this range slice covers
- end (float or int) [ending degree that this range slice covers
- distance (float) [0..](-180..180]) distance in meters to closest range in slice

## Output link specification

output-link
- motor (id) command motors directly
- left (float) [percent throttle
- right (float) [-1.0..1.0](-1.0..1.0]) percent throttle
- status (string) [executing, complete, error](accepted,)
- set-velocity
- linear-velocity (float) [meters per second forward or reverse
- angular-velocity (float) [-180..180](-0.5..0.5]) rotation, degrees per second, positive is left turn
- status (string) [executing, complete, error](accepted,)
- set-heading
- yaw (float or int) [target yaw (modded, values outside this bounds OK)
- status (string) [accepted, executing, interrupted, complete, error](-180..180])
- stop (id) graceful stop
- status (string) [executing, interrupted, complete, error](accepted,)
- estop (id) emergency stop
- status (string) [complete](accepted,)
- add-waypoint (id) enter a waypoint into the system, enabled
- id (string) user-defined identifier string
- x (float) x position in meters
- y (float) y position in meters
- status (string) [complete, error](accepted,)
- remove-waypoint (id) remove the waypoint from the system
- id (string)
- status (string) [complete, error](accepted,)
- enable-waypoint (id) enable a previously disabled waypoint
- id (string)
- status (string) [complete, error](accepted,)
- disable-waypoint (id) disable an enabled waypoint
- id (string)
- status (string) [complete, error](accepted,)
- send-message
- destination (string) [target of message, currently only 'say' is valid, which is text to speech
- first (id)
- word (string)
- next (id or string 'nil' to end)
- status (string) [accepted, complete, error](say])
- remove-message (id) remove a specific message from the received-messages list
- id (string)
- status (string) [complete, error](accepted,)
- clear-messages (id) remove all messages from received-messages list
- status (string) [complete](accepted,)
- configure (id) set configuration parameters
- yaw-format (string) [int](float,) use integer data types for yaw
- offset-x (float) relocate origin
- offset-y (float) relocate origin
- status (string) [complete, error](accepted,)