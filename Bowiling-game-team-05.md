# 🏆 Bowling Mechatronic Project Team

## 👨‍🏫 Mentor
**NANDISH HUMBI Sir**

---

## 👩‍💻 Team Information

| SL No | Name of the Student | Roll Number | USN           | Email ID                       | Phone Number |
|:------:|--------------------|:-------------:|:--------------|:--------------------------------|:--------------:|
| 1 | Shweta | 2451 | 01FE25BEE122 | [01fe25bee122@kletech.ac.in](mailto:01fe25bee122@kletech.ac.in) | 9019037864 |
| 2 | Bhavani | 2464 | 01FE25BEE135 | [01fe25bee135@kletech.ac.in](mailto:01fe25bee135@kletech.ac.in) | 8867176520 |
| 3 | Aishwarya | 2468 | 01FE25BEE139 | [01fe25bee139@kletech.ac.in](mailto:01fe25bee139@kletech.ac.in) | 6362484790 |
| 4 | Swati | 2466 | 01FE25BEE137 | [01fe25bee137@kletech.ac.in](mailto:01fe25bee137@kletech.ac.in) | 9844516820 |
| 5 | Basavaraj | 2405 | 01FE25BEE068 | [01fe25bee068@kletech.ac.in](mailto:01fe25bee068@kletech.ac.in) | 9380016484 |
| 6 | Nagaraj | 2408 | 01FE25BEE071 | [01fe25bee071@kletech.ac.in](mailto:01fe25bee071@kletech.ac.in) | 6362361403 |

---
THE PROBLEM DEFINATION

Need Statement: Game Zone
To design a mini bowling game where the ball is automatically launched towards the pins and after each round the pins reset using mechanical means.And the should allow the user to control the certain variables, such as the speed and angle of the ball release, and game should continue smoothly without manual intervention.


To design a mini bowling game where the ball is automatically launched towards the pins and after each round the pins reset using mechanical means.And the should allow the user to control the certain variables, such as the speed and angle of the ball release, and game should continue smoothly without manual intervention.



# TEAM NUMBER – 05  
## Project Specification Table  

| **No.** | **Questions** | **Answers** | **Objective** | **Function** | **Constraint** | **Code / Parameter Tag** |
|----------|----------------|--------------|----------------|----------------|----------------|---------------------------|
| 1 | How the model should be | Portable | Yes | – | – | `MODEL_TYPE = "Portable"` |
| 2 | Type of automation | Semi-automatic | Yes | – | – | `AUTOMATION_TYPE = "SemiAutomatic"` |
| 3 | Size of the model | Around 1.5 cubic feet | Yes | – | – | `MODEL_SIZE = 1.5` |
| 4 | Type of model | Robust and stable | Yes | – | – | `MODEL_STRENGTH = "RobustStable"` |
| 5 | Time for building the model | Around 3 months | Yes | – | – | `BUILD_TIME = "3_months"` |
| 6 | Time for each game | 4–5 minutes | Yes | – | – | `GAME_TIME = "4_5_minutes"` |
| 7 | Precision of the model | Precise in changing angle & speed while releasing ball | Yes | – | – | `PRECISION_MODE = "High"` |
| 8 | Weight of the model | Within 2 kg | Yes | – | – | `MODEL_WEIGHT = "<=2kg"` |
| 9 | Other features expected | Safety and alert after every game | Yes | – | – | `FEATURES = ["Safety","Alert_After_Game"]` |
| 10 | How materials should be | Safe and durable | Yes | – | – | `MATERIAL_QUALITY = "SafeDurable"` |
| 11 | Goal of the game | To offer fun and enjoyable bowling in limited space | Yes | – | – | `GAME_GOAL = "FunLimitedSpace"` |
| 12 | Ball accuracy | Precise and consistent ball release | Yes | – | – | `BALL_ACCURACY = "High"` |
| 13 | User interface | Simple and intuitive | Yes | – | – | `UI_TYPE = "SimpleIntuitive"` |
| 14 | Operational safety | Include safety measures to prevent harm | Yes | – | – | `SAFETY_FEATURES = "Enabled"` |
| 15 | Material construction | Safe and durable | Yes | – | – | `MATERIAL_TYPE = "SafeDurable"` |
| 16 | Angle adjustment | Adjust and release angle | – | Yes | – | `ANGLE_CONTROL = "Adjustable"` |
| 17 | Speed control | Control the speed of ball released | – | Yes | – | `SPEED_CONTROL = "Variable"` |
| 18 | User input | Receive command and settings from user interface | – | Yes | – | `USER_INPUT = "Enabled"` |
| 19 | Ball loading | Mechanical system | – | Yes | – | `BALL_LOADING = "Mechanical"` |
| 20 | Release mechanism | Automatic release of ball | – | Yes | – | `RELEASE_MECHANISM = "Automatic"` |

---








# TEAM NUMBER – 05  
## Activity 1 – Functional Mapping  

| **No.** | **Functions (User Perspective)** | **Functions (Designer Perspective)** | **Feature Code / Tag** |
|----------|----------------------------------|--------------------------------------|--------------------------|
| 1 | Score display and leaderboard | Creating algorithm with strike detection; store score via database | `SCORE_SYSTEM` |
| 2 | Start/End Game Button | Game control logic; initialize and terminate game sessions | `GAME_CONTROL` |
| 3 | Pin and Ball resetting | Automated pin reloading logic using servo/actuator | `PIN_RESET_SYSTEM` |
| 4 | Ball release and rolling | Ball dispense using servo motor and force control mechanism | `BALL_RELEASE_SYSTEM` |
| 5 | Ball storage system | Tube holder for ball storage and loading mechanism | `BALL_STORAGE` |
| 6 | Aim and angle adjustment | Adjust aim and release angle using potentiometer/controller | `ANGLE_CONTROL` |
| 7 | New player setup | Pins cleared and new set of pins placed automatically | `PLAYER_RESET` |
| 8 | Safety system | Ensure safe operation with emergency stop and low-speed mode | `SAFETY_FEATURE` |
| 9 | External functions | Provide sound effects or LED alerts for each game | `SOUND_ALERT_SYSTEM` |



# TEAM NUMBER – 05  
## Activity 3: Morphological Chart  

| **Serial No.** | **Sub-Functions** | **Means 1** | **Means 2** | **Means 3** | **Means 4** | **Code / Feature Tag** |
|----------------|------------------|--------------|--------------|--------------|--------------|------------------------|
| 1 | Ball Storage | Vertical PVC Tube Hopper | Horizontal Ball Tray Slots | Spring-Loaded Magazine | – | `BALL_STORAGE_SYSTEM` |
| 2 | Ball Feeding & Dispensing | Servo Arm Gate Blocking | Pneumatic Piston Push | Motorised Roller Feed | Vibrating Feeder Platform | `BALL_FEED_SYSTEM` |
| 3 | Smooth Ball Rolling | Low Friction Guide Rails | Slightly Inclined Track | Rubberized Ball Track | Teflon-Coated Surface | `BALL_ROLL_PATH` |
| 4 | Pin Resetting | Rotating Disc Mechanism | Pneumatic Pin Lift | Manual Reset | Stepper Motor Driven | `PIN_RESET_SYSTEM` |
| 5 | Pin Detection | Ultrasonic Sensor | Camera Vision | Pressure Sensor | Magnetic Sensor | `PIN_DETECTION_SYSTEM` |
| 6 | Score Calculation | PC or Tablet-Based Control | Arduino with Keypad | Smartphone App | Real-Time Scoring Logic | `SCORING_MODULE` |
| 7 | User Interface | Push Buttons & LED | Touch Screen Panel | Bluetooth / Wi-Fi | Voice Command | `USER_INTERFACE_MODULE` |



# TEAM NUMBER – 05  
## Activity 4: Concept Design  

| **Serial No.** | **Subfunctions** | **Concept 1** | **Concept 2** | **Concept 3** | **Concept 4** | **Code / Feature Tag** |
|----------------|------------------|----------------|----------------|----------------|----------------|------------------------|
| 1 | Ball Feeder Machine | Servo Arm Gate System | Pneumatic Piston Feeder | Motorized Roller Feed | Vibrating Feeder Tray | `BALL_FEEDER_MODULE` |
| 2 | Smooth Ball Rolling | Low-Friction Inclined Rail | Rubberized Ball Track | Teflon-Coated Ramp | Guided Roller Path | `BALL_ROLL_PATH` |
| 3 | String Mechanism Pin Setter | Stepper Motor Pulley System | Gear & Belt Lifting | Servo String Latch | Manual String Reset | `PIN_STRING_SETTER` |
| 4 | Rolling of Ball | Controlled Servo Release | Motorized Launch Wheel | Spring-Loaded Launcher | Gravity-Assisted Roll | `BALL_LAUNCH_SYSTEM` |
| 5 | Pins Resetting | Rotating Disc Resetter | Pneumatic Pin Lift | Stepper Motor Reset Platform | Manual Reset System | `PIN_RESET_SYSTEM` |