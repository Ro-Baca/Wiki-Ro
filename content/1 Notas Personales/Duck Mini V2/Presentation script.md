---
draft: true
---



Development of a Bipedal Robot Pet with Expressive Body Language Using Reinforcement Learning and Affective Computing. 
Bipedal Robot Pet with Expressive Body Language Using Reinforcement Learning and Affective Computing.



==🔴target intelligent pet behaviour==
# Background on social robotics
## Social Robotics
**Here it should be firts the definition of social robotics / social robots**

In the literature (A Survey on the design and evolution of social Robots) H. Mahdi et al. define that social robot designs can be categorized in 3 main eras: 
- The fist that marked the beginning of HRI and robots designed specifically for this examples such as Kismet and AIBO lasted until 2005.
- The second era was mainly focused in humanoid robot designs such as Geminoid and Erica designs and phenomena such as the uncanny valley and the Social Robot paradox where described, it went from 2006 to 2012.
- Lastly in the third era robot designers started exploring non humanoid embodiment and desk robots for domestic use, examples of this are jibo or Anki Vector.

# Problem statement
This paper was published in 2022 since then I personally think that the third era of robotics is also over and evidence of this are events such as the "death" of Jibo when it's company shut down and turned off its cloud servers in 2019. 

Meaning that we are now in the forth era where social robot design are influenced by new technologies such as LLM and embodied AI, this designs are getting closer to create a truly social capable robot, however there is still a barrier to beat regarding the social robot paradox: 
	"When a machine is built for social interaction, it raises human expectations and when it falls short it gets dismissed as a expensive toy; research is still looking for ways to improve social robots and eventually release them to the public."

New Social robot designs can be separated into 3 categoties: 
## Conversational / LLM Desktop Robots
This designs are using AI technology to improve the interacting functionality of the robots aiming to create a more natural and lasting convesation.

Robots: Reachy Mini, LLM-powered desk companions.
Strengths: Demostrate high verbal intelligence; open-ended dialogue
Limitations:  Anthropomorphic speech inflates human expectations to human-level cognition, causing disillusionment when the robot misunderstands context, demonstrating the human robot paradox.

## Non-Verbal Affective Creature Robots
They use Neural Network interfaces for emotional responses to stimuli and are presented in a cute embodiment that make them more dependable in the user. 

Robots: CASIO Moflin, Panasonic NICOBO
Strengths: Avoids the Social Robot Paradox via creature-like non-verbal affect.
Limitations: They cannot express their internal emotional state through whole-body locomotion dynamics or posture making the interaction short and less natural.

## RL-Trained Bipedal Robotic Characters
Robots that use AI technology for movement training rather than speaking capabilities such 

Robots: Disney BDX Droid, Open Duck Mini v2, Pollen Microduck
Strengths: Highly expressive, dynamic whole-body bipedal walking trained via RL and gait imitation in simulation
Limitations: No Internal affect behavior, their policies are driven by velocity commands, they lack social interaction functionalities such as caregiver recognition, internal emotional state, or autonomous personality adaptation.

## The research Gap
While recent affective companion robots, such as Moflin, demonstrate that non-verbal, continuous emotional and personality models can foster long-term user attachment without triggering the Social Robot Paradox, they remain physically limited to small inexpressive movements. Conversely, recent RL bipedal robots focused in autonomous Physical AI platforms , such as the Microduck, achieve dynamic whole-body locomotion, yet focusing on locomotion control and navigation rather than affective human-robot bonding, lacking a capability to foster long-therm social interaction and risking to fall under the Social Robot Paradox. To this date, there is a lack of a mobile social robots capable of continuous user driven emotion and personality modeling with emotion-conditioned RL whole body movement.

In summary
	Current affective companion robots that form emotional bonds and personalities cannot walk, while current RL-trained bipedal robots focus on navigational locomotion rather than user driven emotional states and personality formation.

# Research objectives

Whit this the research objective is to:
	Develop an autonomous bipedal social robot prototype, based on the Open Duck Mini v2 platform, that recognizes its user’s voice and visual presence, maintains a continuous internal emotional state and expresses that state through RL whole-body locomotion and upper-body behaviors.

In order to achieve this the following objectives need to be meet:
1. Construct and calibrate the 14-DoF bipedal  robot based on the Open Duck Mini v2 platform.
2. Implement a co-processing pipeline where the onboard Raspberry Pi Zero 2W executes the real-time RL control loop while an edge coprocessor executes multimodal perception and affective modeling.
3. Develop a perception module that extracts vocal speaker characteristics to distinguish the registered user's vocal features (pitch, energy, speaking rate) and camera-based user tracking.
4. Formulate a continuous dynamical affect model that shifts the robot's baseline mood and reactivity based on the cumulative history of user interactions.
5. Generate multiple emotionally distinct reference gaits and train an emotion-conditioned locomotion policy that takes the emotional parameters alongside velocity commands as policy inputs, coordinated with upper-body animations and generative vocalizations.

==🔴Target phones for UDP comunication

# Methodology

## Baseline Platform Construction & Sim-to-Real Verification
- Assemble the Open Duck Mini v2.
- Calibrate joint zero offsets and IMU frames, and verify baseline 50 Hz sim-to-real walking before modifying the policy.
- Implement a UDP communication between the Raspberry Pi Zero and the local co-processor for high-level affect and perception loop.

## Multimodal User Perception Pipeline
- Use a pretrained speaker embedding model to compare incoming speech segments against the user's recorded voiceprint.
- Extract fundamental frequency, energy, and speech rate to map non-verbal vocal tone onto an emotional stimulus vector so the robot responds to how the user speaks, like a pet will do.
- Implement a person detection module on the camera stream to compute forward velocity commands to approach the user when called.

##  Emotion and Personality Architecture
Design a behavioral engine that separates the robot's internal state into two connected layers operating at different moments:

- Short-Term Emotional Response for Immediate Reactions: Represent the robot's instant moment feelings along two continuous dimensions how anxious or relaxed it feels and how calm or thrilled it is. Shift the robot's current emotional state in real time in response to immediate sensory events (hearing its user's voice, detecting a warm vs. harsh vocal tone, being left alone), and naturally return toward a resting baseline mood when no interaction is occurring.
- Long-Term Personality Formation: Enable the robot to develop an individualized "personality" based on the cumulative history of how its user treats it over time. Slowly adjust the robot's resting baseline mood and emotional sensitivity across repeated interactions, so a robot that consistently receives affectionate vocal tones and gentle interaction gradually becomes more outgoing and responsive, whereas one that is frequently ignored or startled develops a shyer, more cautious demeanor.

## Emotion-Conditioned RL Locomotion in MuJoCo
- Parameterize the reference motion generator across key regions of the Emotion plane (varying trunk pitch, com height, step clearance, step frequency, and head bobbing amplitude) and fit polynomial coefficients for each emotional archetype.
- Extend the actor observation vector with the emotion conditioned inputs blending the corresponding reference gait in the imitation reward term while keeping domain randomization (mass, friction, motor strength, backlash) for sim-to-real transfer. Esencialy training an emotion-conditioned locomotion policy 
- Coordinated Non-Verbal Channels: Couple the emotional state to the ear antenna angles, eye LED blink cadence, and pitch/tempo-modulated non-verbal sounds.

## Experimental Validation
### Technical Benchmarks:
- Measure user vs. impostor speaker verification.
- Measure sim-to-real locomotion stability across all 4 quadrants of the emotional plane.
- Benchmark onboard and co-processed loop timing.

### HRI User Study 
- Body Emotion Legibility: 
Participants may identify the robot's displayed emotion across the 4 quadrants of the emotional plane, measuring emotion recognition accuracy and perceived animacy.

- User Bonding and Interaction:
Participants register their voice and interact across structured scenarios (calling, praising, petting, comforting, etc.)  for measuring the perceived care and empathy ratings via the Godspeed Questionnaire and the Inclusion of Other in the self attachment scale. 
==🔴Check questionares from good papers and conferences

# Milestones

- M1: Robot walks stably under baseline joystick control; all 14 servos, IMU, I2S audio, camera, and antennas pass functional tests.

- M2:  One unified policy transitions between distinct emotional walking styles and postures in MuJoCo and on the physical robot.

- M3: Robot reliably distinguishes user's voice from strangers, turns/walks toward user, and detects positive vs. harsh vocal tone and petting.

- M4: The Robot autonomously shifts emotional state in real time during interaction and exhibits measurable personality divergence across repeated positive vs. neglectful test runs.

- M5: User study for Emotion Legibility and Caregiver Bonding.

nmcli connection delete ethernet
nmcli connection add type ethernet
nmcli connection up pi-usb