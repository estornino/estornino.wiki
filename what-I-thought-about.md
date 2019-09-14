# topic
## name
Liang niao, starling, estornino have same meaning in Chinese, English and Spanish.  The previous two have been taken, so I choose the 3rd one. There's the most population talking in the 3 languages on this planet. 

## scope
### At the beginning
Estornino is a rust project, the reason is it's managed code for handling all kinds of problems caused by pointers defined and used by developers. It's compile and run with high efficiency compare to currently those most popular high-end languages. Efficiency if very important, it's not only for amusement equipment.

### When driving to office @09/13/2019
 
#### background:
  The tests for reverse engineering on my 2014 Subaru forester - capture can message, analyze it and replay on the can bus through the OBD II interface; the goal of the reversing engineering is to get control to "acceleration" (acceleration pedal position), brake, steering for the car, so the next steps will be adding MMW radar, camera,  processing the radar/camera info and based on the radar/camera to control the vehicle. 
  The reverse engineering is the first step for car controlling, but it's not going smoothly. Acceleration pedal position info will be transferred into ECM directly instead to PCM, in this way, it increases the difficulty for the vehicle control. 

#### **CAN bus gateway**: 
  The idea just come to my mind this morning, possibly is the above test on the vehicle not smoothly ran. Instead taking much time on uncertain vehicle (Toyota may have more chances to get succeeded for such controlling test), focus on middle layer software to define a general control icons may be more useful for different vendors' vehicle.

To Upper layer by providing general interfaces, the input source such as vehicle sensors, or the information comes from the modern wireless network such as 5G/wifi, can be easily received by system and pass to the input handler plugin (IHP). The IPH layer can do init command parsing and/or pass through to the decision controller (DC), by register customized DC operator here, the input info for will be processed by DC operator and pass to EC through the common API; EC will received the execution request will authenticate and verify the DC-id and calling the matching EC operator that previous registered; before the system running the EC need to be registered and up running - these functions provided and verified by EC. EC adapter simply calling the matching command to EU through the APIs provided by EC.

Towards the equipment including vehicle, industry robot, drone, medical machines and etc., 

(Topology figure - To be added)

![HR-draft-0 1](https://user-images.githubusercontent.com/53363235/64900419-f6032700-d645-11e9-8fb5-31f9aa928c94.png)
(Architecture figure)

# Operator
## ADAS operators:
   The following operations to the target vehicles could be defined:
### Acceleration
### Turning
### Braking
### Signaling
### Horn
### Air Condition
### Entertainment 
### Window (brush)
### Extended Interface 

## Robot system
## Medical Equipment
## Drone
### 
# reference