# topic
## name
Liang niao, starling, estornino have same meaning in Chinese, English and Spanish.  The previous two have been taken, so I choose the 3rd one. There's the most population talking in the 3 languages on this planet. 

## scope
### At the beginning
Estornino is a rust project, the reason is it's managed code for 

### When driving to office @09/13/2019
 
#### background:
  The tests for reverse engineering on my 2014 Subaru forester - capture can message, analyze it and replay on the can bus through the OBD II interface; the goal of the reversing engineering is to get control to "accleartion" (accleration pedal position), brake, steering for the car, so the next steps will be adding MMW radar, camera,  processing the radar/camera info and based on the radar/camera to control the vehicle. 
  The reverse engineering is the first step for car controlling, but it going not smoothly. Acceleration pedal position info will be transferred into ECM directly instead to PCM, it increases the difficulty for the vehicle contorl. 

#### **CAN bus gateway**: 
  The idea just come to my mind this morning, possibly is the above test on the vehicle not smoothly ran. Instead taking much time on uncertain vehicle (Toyota may have more chances to get succeeded for such controlling test), focus on middle layer software to define a general control icons may be more useful for different vendors' vehicle.

##### categories:
   The following operations to the target vehicles could be defined:
###### Acceleration
###### Turning
###### Braking
###### Signaling
###### Horn
###### Air Condition
###### Entertainment 
###### Window (brush)
###### Extended Interface 
## reference