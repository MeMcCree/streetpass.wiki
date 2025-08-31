# StreetPASS Entities

StreetPASS Entities are all already existing entities in the source engine,
they are just named in a special way so that the script detects them and applies thier logic.

Setting up an SP Entity is just as easy as giving it a correct [`targetname`](https://developer.valvesoftware.com/wiki/Targetname) in hammer editor
no custom outputs or inputs are required. 

SP Entities can also use [User Inputs](https://developer.valvesoftware.com/wiki/User_Inputs_and_Outputs) to allow for more custimization 
in your map

**[ basic entity setup ]** <br>
![sp_swapzone_setup](https://github.com/user-attachments/assets/f6328eab-9cac-4076-ab72-2817ce5bb0b4)

# sp_swapzone
`sp_swapzone` is a entity that couses the side swaps in StreetPASS
it is made using a [`trigger_multiple`](https://developer.valvesoftware.com/wiki/Trigger_multiple) 

`sp_swapzone` has 3 outputs:
* `OnUser1` - the sides had been switched by any team
* `OnUser2` - the sides had been switched by a red player
* `OnUser3` - the sides had been switched by a blu player

**[ sp_swapzone entity setup ]** <br>
![sp_swapzone_setup_1](https://github.com/user-attachments/assets/f6328eab-9cac-4076-ab72-2817ce5bb0b4)
![sp_swapzone_setup_2](https://github.com/user-attachments/assets/89d4acde-4aa4-479c-bd00-48a204b8db4b)

# sp_swapzone_visual
`sp_swapzone_visual` is a entity that teleports on the `x` and `y` axis to the position where the ball was during a side swap in StreetPASS
it can be made using any entity

`sp_swapzone_visual` has 3 outputs:
* `OnUser1` - the sides had been switched by any team
* `OnUser2` - the sides had been switched by a red player
* `OnUser3` - the sides had been switched by a blu player

**[ sp_swapzone_visual entity setup ]** <br>
![sp_swapzone_visual_setup](https://github.com/user-attachments/assets/bd9be269-7d26-4aeb-a7e0-68f76e087c8f)

# sp_no_ball_zone
`sp_no_ball_zone` is a entity that disables the ball pickup for the defenders team in StreetPASS
it is made using a [`trigger_multiple`](https://developer.valvesoftware.com/wiki/Trigger_multiple) 

`sp_no_ball_zone` has 3 outputs:
* `OnUser1` - ball pickup was disabled for any player
* `OnUser2` - ball pickup was disabled for a red player
* `OnUser3` - ball pickup was disabled for a blu player

**[ sp_no_ball_zone entity setup ]** <br>
![sp_no_ball_zone_setup_1](https://github.com/user-attachments/assets/92db2230-1b45-45c8-9b6a-c67d334176f4)
![sp_no_ball_zone_setup_2](https://github.com/user-attachments/assets/5a721c43-bd85-48cf-bb37-cbf078464a1e)

# sp_no_ball_zone_visual
`sp_no_ball_zone_visual` is a entity that teleports on the `x` and `y` axis to the position where the player was when he came in contact with sp_no_ball_zone trigger
it can be made using any entity

`sp_no_ball_zone_visual` has 3 outputs:
* `OnUser1` - crossed by a player of any team
* `OnUser2` - crossed by a red player
* `OnUser3` - crossed by a blu player

**[ sp_no_ball_zone_visual entity setup ]** <br>
![sp_no_ball_zone_visual](https://github.com/user-attachments/assets/33efee00-4bb4-45a7-9e99-f7dd3f581c00)

# sp_attackers_protection
`sp_attackers_protection` is a entity that teleports defenders that are inside of it to thier spawn when the ball spawns in StreetPASS
it is made using a [`trigger_multiple`](https://developer.valvesoftware.com/wiki/Trigger_multiple) 

📝 Note: protection triggers of the same type must be combined into one entity

`sp_attackers_protection` has 0 outputs

**[ sp_attackers_protection entity setup ]** <br>
![sp_attackers_protection_setup_1](https://github.com/user-attachments/assets/76987d87-2816-4677-a6b2-c556b2c9c5a6)
![sp_attackers_protection_setup_2](https://github.com/user-attachments/assets/5a721c43-bd85-48cf-bb37-cbf078464a1e)

# sp_defenders_protection
`sp_defenders_protection` is a entity that teleports attackers that are inside of it to thier spawn when the ball spawns in StreetPASS
it is made using a [`trigger_multiple`](https://developer.valvesoftware.com/wiki/Trigger_multiple) 

📝 Note: protection triggers of the same type must be combined into one entity

`sp_defenders_protection` has 0 outputs

**[ sp_defenders_protection entity setup ]** <br>
![sp_defenders_protection_setup_1](https://github.com/user-attachments/assets/49abd66e-efea-47be-b50d-f162ef78262a)
![sp_defenderS_protection_setup_2](https://github.com/user-attachments/assets/5a721c43-bd85-48cf-bb37-cbf078464a1e)

# visualizer
`visualizer` is a entity that creates the ring around the goal for the defenders team in StreetPASS
it is made using a [func_passtime_goal](https://developer.valvesoftware.com/wiki/Func_passtime_goal)

`visualizer` has 0 outputs

**[ entity setup ]** <br>
![visualizer_setup_1](https://github.com/user-attachments/assets/624a11ec-2b19-4816-8f48-965b27663449)
![visualizer_setup_2](https://github.com/user-attachments/assets/8cd1ac29-2ef4-4ed8-9daf-16be69579a12)

# skip
`skip` is a entity that allows for a func_passtime_goal to be made without it being interacted with by the gamemode logic in StreetPASS
<br>it is made using a [func_passtime_goal](https://developer.valvesoftware.com/wiki/Func_passtime_goal)

`skip` has 0 outputs

**[ skip entity setup ]** <br>
![skip_setup](https://github.com/user-attachments/assets/92aabf3c-8887-4c43-ba17-ee4d95873e04)

