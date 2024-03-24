### .DEF
These files define the properties of all enemies on a per-level-basis. They are found in Terminal Velocity and Fury3. It contains also a list of where all the objects are placed within the map/tunnel. The first number gives the number of object definitions. Every object definition has the following format:
<pre>
logic, unknown, bbox_radius, cx, cy, cz, complex_model, simple_model
thrust_speed, rotation_speed, fire_speed, fire_strength, weapon
show_on_briefing, create_randomly, powerup_probability, powerup
num_rnd_fire_verts, fire_vert#1, fire_vert#2, fire_vert#3 ...
;NewHit
num_new_hboxes, hbox#1_vert, hbox#1_size, hbox#2_vert, hbox#2_size ...
!NewAtakRet
attack_dist, retreat_dist, object_is_boss, unknown
Description line
#New2ndweapon
fire_spread, 2nd_wpn, 2nd_wpn_dist, fire_velocity
%SFX
boss_fire_sfx
boss_yell_sfx
</pre>
`Logic` describes the behavior of the object. 42 types are available:

![Terminal Velocity DEF Logics](https://raw.githubusercontent.com/wiki/jtrfp/jtrfp/images/TV_Logics.png)

The `bbox_radius` should give the size of the bounding box but changing this parameter has no effect in-game. The next vector (`cx, cy, cz`) defines a pivot point for off-center rotation. This way, the object can rotate around a different point than its center. The engine switches between `complex_model` and `simlpe_model` depending on the distance to the camera. The `thrust_speed` parameter gives the object's forward speed measured in terrain units per second. The `rotation_speed` is measured in 65536 units per second. `Fire_speed` is the delay between each shot. 65536 = one second. Lower means faster fire interval. `Fire_strength` is the damage inflicted to the player per shot. If this parameter is 65536, the player's ship is destroyed with one hit! `Weapon` can be one of 19 available weapon types (see table below). If `show_on_briefing` is set to `1`, the object appears in the briefing sequence before the level starts. If `create_randomly` is set to `1`, this object is generated in random spots and in random time intervals around the player (not in easy-mode). At least one object of this type must already be placed in the map or the game crashes as soon as it tries to spawn the object. Also, when all instances of this object type are destroyed before the game spawned a new one, the complete spawning process is canceled. The `powerup_probability` parameter is self explanatory. It's in percent. The `powerup` parameter specifies the powerup (see table below) which appears after the object is destroyed.

Enemies can fire their weapon from more than one point. The `num_rnd_fire_verts` parameter is used for this. It defines the number of random vertices, directly followed by an `array of vertices` used for different "muzzle positions". The helicopters for example have 2 vertices defined. One for each missile launcher.

The object's bounding box is usually calculated from the outer most vertices of the model file but the engine supports an arbitrary number of hit boxes (up to 8) with different sizes. The `num_new_hboxes` parameter is used for this. It defines the number of hit boxes for the object, directly followed by an `array of pairs of numbers`. The first number of each pair is the vertex, the second number is the size. This array overrides the object's original bounding box. This way, special hit regions can be specified - often used for bosses. The hit boxes are always cubic in shape. **Chuck note:** _The length of this array following `;NewHit`, regardless of `num_new_hboxes` is 17 (`num_new_hboxes` plus 8 pairs), except in `DATA\ASTROID.DEF` Line 124, where there are 9. (`num_new_hboxes` plus 4 pairs) List elements beyond the range given by `num_new_hboxes` are ignored._

`Attack_dist` is the distance at which the object turns towards the player and attacks with its primary weapon. `Retreat_dist` is the distance at which the object turns away from the player and stops attacking. If `object_is_boss` is set to `1`, the object becomes invisible until it's "activated" by a navigation point of type 5 (see NAV section). The `description line` is self explanatory. The `fire_spread` parameter can be set to one of 3 spread patterns (see table below). All values >2 will cause a crash! `2nd_wpn` gives the object the ability to fire a second weapon even when in "retreat mode". `2nd_wpn_dist` is the distance at which the weapon is fired. The fire direction of the 2nd weapon is independent of the object's orientation. `Fire_velocity` is the speed of the bullets/lasers measured in 1048576 units per second. `Boss_fire_sfx` can be used to replace the sound effect for the primary weapon. `boss_yell_sfx` works the same way but is pretty useless.  

The table shows all possible values for their respective parameters:

![Terminal Velocity DEF Logics](https://raw.githubusercontent.com/wiki/jtrfp/jtrfp/images/TV_DEFTable.png)

The 4 lines `;NewHit`, `!NewAtakRet`, `#New2ndweapon` and `%SFX` are section markers. The important thing is the first character. These are needed to tell the engine if the following definition section is part of the current definition block or not. If one or more of these markers are not found, the parser assumes that the respective section is not included in the current block. As consequence, there are 5 different block formats. Directly after the object definition follows the object placement list. The first number gives the number of objects on the map/in the tunnel. Each entry has the following format:
<pre>
def_index, strength, X ,Y ,Z , pitch, roll, yaw 
</pre> 
`Def_index` corresponds to a number in the object definition section of the DEF file, beginning at 0. `Strength` is self explanatory. When this parameter is 65536, it's equal to the strength of the player's ship. When zero, no object is placed. `X, Y, Z` is the starting vector for the object and `pitch, roll, yaw` is the starting rotation of the object. Up to 500 objects can be placed in the map. Higher numbers will cause a crash. If an object with invalid index number is placed, the game shows a radar-spot but no actual object.
