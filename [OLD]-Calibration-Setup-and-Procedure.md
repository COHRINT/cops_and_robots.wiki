**NEEDS MAJOR REVISION - DO NOT TRUST THE CONTENT BELOW**
---

# Environment Setup
1. Turn on and calibrate the Vicon system
2. Run `roslaunch cops_and_robots calibration_track.launch` on Deckard, Roy and Mary
3. Run `roslaunch cops_and_robots calibration_world.launch` on Orion
4. Open a new browser tab at http://recuv.colorado.edu/~sweet/cohrint/?q=projects/cops-and-robots/interface and sign in
  1. If no calibration profile is associated with your user profile (or if you want to re-calibrate) press the "Calibrate" button inside the codebook block.
5. Place Deckard, target robots, walls and objects in relation to their map outlines
6. Once placed, hit the play button to begin calibration

# Data-gathering Process
1. Deckard begins its pre-defined track around the environment, catching several glimpses of dynamic targets, walls, and static objects
2. User can provide codebook input at any time. The codebook is initially fixed with a list of predefined terms:
  * nouns (e.g. the blue robot)
    * wall + classifier
    * target + classifier
    * object + classifier
  * temporality
    * is
    * was
    * will be
  * negativity
    * [blank]
    * not
  * descriptor (e.g next to)
    * heading
    * moving
    * near
    * next to
    * far from
  * qualifier (e.g. the red wall)
    * N/E/S/W
    * quickly + N/E/S/W
    * slowly + N/E/S/W
    * [noun]

#Classification Process
Note that, initially, the human sensor will be calibrated with static targets and position measurements only, then compared to previously established human calibrations.

1. Throughout the data-gathering phase, `rosbag` is running, capturing all timestamped ROS messages. This includes:
  * Codebook-based user input
  * Positions and velocities of Deckard, targets, walls and objects
  * RGB camera data
2. Once the data-gathering phase is over, load the generated bag file into `roslaunch cops_and_robots calibration_classify.launch` on Orion
3. `calibration_classify.launch` will generate a multimodal softmax distribution that models your codebook inputs. This calibration profile linked to your Drupal profile and stored on the RECUV server.
4. Now you can give calibrated sensory input to Deckard. Happy hunting!