*All information here is to our best knowledge, is is not proven by any official reference manual by Microsoft or [[Terminal Reality]].* This article is an early work-in-progress and is subject to significant changes.

SIT files are ASCII text files, line-terminated with 0D 0A used for describing a track such as display in game UI, lap times, and the placing of models in circuits. Most fields are self-documented in a line above said field. The asterisk lines shown are exactly as they are given in the file. SIT files are relatively large.

Ints below are 32-bit signed parsed from ASCII, floats are IEE754 parsed from ASCII, boolean are parsed from ASCII '1' or '0'

## Description

The header block is formatted as follows:

|Entry|Format|Description|
|------|------|--------------|
|lvl_file.lvl                  |(string)
|!Race Track Name
|race_track_name               |(string)
|Race Track Locale
|race_track_locale             |(string)
|Track Longtitude, Latitude||Misspelled "Longitude" is consistent between SIT files
|track_lon,track_lat           |(int),(int)|These numbers don't seem to correlate with reality.
|Track Logo .BMP file
|track_logo.bmp                |(string)
|Track Map .BMP file
|track_map.bmp                 |(string)
|Track Fly-By .AVI file
|track_flyby.avi               |(string)
Track Announcer .AVI file
|track_announcer.avi           |(string)
Track Description .TXT file
|track_description.txt         |(string)
|Track Race Type
|track_race_type               |(int)|0=Hill Climb, 1=Drag, 2=Race, 3=Rally, 4=Rumble
|@Redbook Audio Track
|redbook_audio_track           |(int)| The audio-CD (redbook) track number to use as background music if available
|viewmode,spotd,spotp,spoth,zoom
|viewmode,spotd,spotp,spoth,zoom|(int),(int),(int),(int)|spotd,spotp,spoth are missing from MTM1 HILLCLIM.BIN
|$racetime, raceStartTime, dragDebugTimer
|race_time, race_start_time, drag_debug_timer |(float),(float),(float)
|controlflag, autoShift, autoStage, bothStaged, bothStagedPrev
|control_flag, auto_shift, auto_stage, both_staged, both_staged_prev|(boolean)(boolean)(boolean)(boolean)(boolean)
|stageComFlag, bonusLapFlag
|stage_com_flag, bonus_lap_flag|(boolean)(boolean)

...next comes a deprecated "Your Truck" identifier:

|Entry|Format|Description|
|------|------|--------------|
|*** Your Truck (Not used anymore) ***

...followed by a Vehicle State Block. This type of block returns later in the file for the states of other vehicles.

|Entry|Format|Description|
|------|------|--------------|
|*********************************************
|truckFile
|truck.trk|(string)|TRK file describing the general appearance and behavior of the vehicle
|ipos||Probably stands for 'initial position'
|init_pos_x,init_pos_y,init_pos_z|(float),(float),(float)
|bvel
|init_vel_x,init_vel_y,init_vel_z|(float),(float),(float)
|theta,phi,psi|
|init_theta,init_phi,init_psi|(float),(float),(float)
|p,q,r|
|p,q,r|(float),(float),(float)
|faxle.angle,faxle.steering_angle|
|front_axle_angle,front_axle_steering_angle|(float),(float)
|faxle.rtire.on_gnd,faxle.ltire.on_gnd
|front_axle_right_tire_on_ground, front_axle_left_tire_on_ground|(boolean)(boolean)
|raxle.angle,raxle.steering_angle|
|rear_axle_angle,rear_axle_steering_angle|(float),(float)
|raxle.rtire.on_gnd,raxle.ltire.on_gnd
|rear_axle_right_tire_on_ground, rear_axle_left_tire_on_ground|(boolean)(boolean)
|xm.gear
|transmission_gear|(int)
|ap.autopilot,ap.cnumber|
|autopilot_enable(?),autopilot_cnum|(boolean)(boolean)
|ap.speed_control,ap.course_control,ap.lasterror|
|autopilot_speed_control,autopilot_course_control,autopilot_last_error|(float)(float)(float)
|!ap.courseToFollow
|autopilot_follow_course|(boolean)
|$heliTimer,heliTheta,heliPhi,heliPsi
|helicopter_timer,helicopter_theta,helicopter_phi,helicopter_psi|(float),(float),(float),(float)|Helicopter timer and heading
|heliPos|
|heli_pos_x, heli_pos_y, heli_pos_z|(float)(float)(float)|Helicopter position. Entries after this row in the "Your Truck" block are missing from MTM1 HILLCLIM.SIT
|^segments,laps,staged,bonusLaps,finishedRace,nextcheckpoint
|num_segs,num_laps,num_staged,num_bonus_laps,race_finished,next_check_point|(int),(int),(int)?,(int)?,(boolean)
|totalracetime,fastestLap,dragTimer
|total_race_time,fastest_lap,drag_timer|(float),(float),(float)

... next in the Vehicle State Block is a list of 20 `Lap Time` sub-blocks, each having 20 `Checkpoint time` entries within it:

|Entry|Format|Description|
|------|------|--------------|
|`***Lap time***`|
|lap_time|(float)|
|`*****Checkpoint times*****`|
|checkpoint_time[n]|(float)|There are 20 of these entries within this one sub-block, title not repeated

Next block is an brief entry of how many Vehicle State Blocks are to follow:
|Entry|Format|Description|
|------|------|--------------|
|`***Vehicles***`|
|num_vehicles|(int)|Number of vehicle state blocks to follow.

... followed by `num_vehicles` Vehicle State Blocks.

Next is the Ramps Block header specifying how many Ramp blocks follow. If there are no ramps, the block still exists and specifies zero:
|Entry|Format|Description|
|------|------|--------------|
|`*** Ramps ***`
|num_ramps|(int)|Number of Ramp Blocks to follow

...each Ramp Block specifies placement and appearance:
|Entry|Format|Description|
|------|------|--------------|
|*********************************************
|ipos||
|init_pos_x,init_pos_y,init_pos_z|(float),(float),(float)
|theta,phi,psi|
|init_theta,init_phi,init_psi|(float),(float),(float)
|model|
|model_bin|(string)|.BIN file for dipslaying the ramp
|mass|
|mass|(float)|Mass of the ramp
|bvel
|init_vel_x,init_vel_y,init_vel_z|(float),(float),(float)
|p,q,r|
|p,q,r|(float),(float),(float)

...and then comes the Boxes Header Block. Again if no Boxes exist, the number specified is zero:

|Entry|Format|Description|
|------|------|--------------|
|`*** Boxes ***`
|num_boxes|(int)Number of Box Blocks to follow

Each Box Block is formatted similarly to Ramp Blocks, with the addendum of  !type_flags, priority, SFX, and an unknown int pair:

|Entry|Format|Description|
|------|------|--------------|
|*********************************************
|ipos||
|init_pos_x,init_pos_y,init_pos_z|(float),(float),(float)
|theta,phi,psi|
|init_theta,init_phi,init_psi|(float),(float),(float)
|model||Mutually exclusive with "length,width,height" entry below.
|model_bin|(string)
|length,width,height||Mutually exclusive with "model" entry above.
|len,width,height||(float),(float),(float)
|mass|
|mass|(float)
|bvel
|init_vel_x,init_vel_y,init_vel_z|(float),(float),(float)
|p,q,r|
|p,q,r|(float),(float),(float)
|!type,flags
|box_type,box_flags|(int),(int)|
|priority|
|priority|(int)
|@sound effect entries
|sfx_wav|(string)|Path to .WAV file. Used for sounds on impact.
|unknown_wav|(string)|Path to .WAV file. Usually set to 'null.wav'
|unknown1,unknown2|(int),(int)

Next the Cylinders Header Block specifies the number of Cylinder Blocks which will follow. If there are no Cylinder Blocks, the Header specifies zero. In MTM1, the number of specified Cylinders is always zero:

|Entry|Format|Description|
|------|------|--------------|
|'*** Cylinders ***'
|num_cylinders|(int)|Number of Cylinder blocks to follow

[Cylinder Block Definition Pending]

Next the Top Crush Header Block specifies the number of Top Crush Blocks which will follow. If there are no Top Crush blocks, the Header specifies zero:

|Entry|Format|Description|
|------|------|--------------|
|'*** Top Crush ***'
|num_top_crush|(int)|Number of Top Crush blocks to follow

A Top Crush Block is formatted as follows:
|Entry|Format|Description|
|------|------|--------------|
|*********************************************
|ipos
|pos_x,pos_y,pos_z|(float)(float)(float)
|ipos2
|pos2_x,pos2_y,pos2_z|(float)(float)(float)
|theta,phi,psi
|theta,phi,psi|(float)(float)(float)
|modelName||
|wrec_bin|(string)|.BIN path for crushable model|Mutually exclusive with "length,width,height" and "length2,width2,height2" below.
|cabModelName
|wrec2_bin|(string)|.BIN path for crushable cab model
|length,width,height||
|len,width,height|(float),(float),(float)|Mutually exclusive with "modelName" and "cabModelName" above.
|length2,width2,height2||
|len2,width2,height2|(float),(float),(float)|Mutually exclusive with "modelName" and "cabModelName" above.
|mass
|mass|(float)
|bvel
|init_vel_x,init_vel_y,init_vel_z|(float),(float),(float)
|p,q,r|
|p,q,r|(float),(float),(float)

Next the Course Header Block specifies the number of Course Blocks which will follow and their direction. If there are no Course Blocks, the Header specifies zero:
|Entry|Format|Description|
|------|------|--------------|
|clCount,course_direction|
|num_course_blocks,course_direction|(int)|

Each Course Block describes a start/end point, poorly-understood info and track width. The asterisk bar is followed by a space and a progressive sequence of odd numbers starting with 1:

|Entry|Format|Description|
|------|------|--------------|
|********************************************* [n]| Where n = 1,3,5,7,9...||
|ctype,cspeed_type|||
|courseblock_type,courseblock_speed_type|(int),(int)|Poorly understood|
|cstart
|start_x,start_y,start_z|(float)(float)(float)|Startpoint of segment|
|cend|||
|end_x,end_y,end_z|(float)(float)(float)|Endpoint of segment
|cdec_point,cspeed,lastentry
|dec_point,courseblock_speed,last_entry|(float)(float)(int? boolean?)
|&cSpeedLimit,cTrackWidth
|speed_limit,track_width|(float)(float)||

The Extended Course Definition header block is next to specify how many extended course definitions follow:
|Entry|Format|Description|
|------|------|--------------|
|num_ext_course_defs|(int)|Number of extended course definition blocks below

... and like the Course Header Blocks, the extended Course Header Blocks specify the number of Extended Course Blocks, but with an extra [Course x] label where x starts at 1 :
|Entry|Format|Description|
|------|------|--------------|
|[Course x] clCount,course_direction|
|num_course_blocks,course_direction|(int)|

... and like the Course Blocks, the asterisk lines end in an odd number starting with 1:

|Entry|Format|Description|
|------|------|--------------|
|********************************************* [n]| Where n = 1,3,5,7,9...||
|ctype,cspeed_type|||
|courseblock_type,courseblock_speed_type|(int),(int)|Poorly understood|
|cstart
|start_x,start_y,start_z|(float)(float)(float)|Startpoint of segment|
|cend|||
|end_x,end_y,end_z|(float)(float)(float)|Endpoint of segment
|cdec_point,cspeed,lastentry
|dec_point,courseblock_speed,last_entry|(float)(float)(int? boolean?)
|&cSpeedLimit,cTrackWidth
|speed_limit,track_width|(float)(float)||

Next is the Stadium Block
|Entry|Format|Description|
|------|------|--------------|
|`*** Stadium ***`|
|stadiumFlag,stadiumModelName|
|stadium_flag,stadium_model|(int?boolean?),(string)|.BIN path to stadium model

And last is the Backdrop Block:
|Entry|Format|Description|
|------|------|--------------|
|`*** Backdrop ***`|
|backdropType,backdropCount
|backdrop_type, num_backdrops|(int?boolean?)(int)
|backdropModelName
|backdrop_bin|(string)|.BIN path to backdrop model
